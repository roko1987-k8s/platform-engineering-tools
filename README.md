# platform-engineering-tools

Catálogo central de las **tools de plataforma** de los clústeres de los equipos (EKS y AKS). El Tools Agent instala
Argo CD con Helm y abre un PR al repo gitops con la carpeta del clúster; Argo CD instala el resto desde esa carpeta.
Solo herramientas open source; mismos charts, repositorios y versiones en todas las nubes.

| Ruta | Contenido |
|---|---|
| `versions/main.tf` | **Único sitio con versiones** y con obligatoria (`required = true`, se instala siempre en las nubes de su `clouds`; p. ej. el AWS Load Balancer Controller solo en AWS) u opcional (`false`, solo si el equipo la marca). Solo datos: nadie ejecuta Terraform sobre él |
| `catalog/tools.yaml` | Esquema `adp-tools-catalog-v2`: estructura técnica de cada herramienta (repositorio permitido, chart, release, namespace, orden, dependencias) y cómo se detecta en el clúster; sin versiones |
| `values/base/<values>.yaml` | Values comunes de cada release |
| `values/aws/`, `values/azure/` | Solo lo que cambia por nube (p. ej. `storageClass`) |
| `config/<herramienta>/base/` | Recursos de plataforma que Argo CD aplica después del chart de esa herramienta (`config` en el catálogo): el Gateway de Istio, las políticas de Kyverno |

## Políticas de Kyverno (`config/kyverno/base`)

Guardrails de admisión iguales en EKS y AKS. Kyverno es **obligatorio** y se instala **último**, después de todas
las herramientas. Aplican **solo en los
namespaces de los equipos** (`d0*`: `d001`, `d011`…); el resto lo gobierna el catálogo. Empiezan en **`Audit`**:
solo reportan (PolicyReports) y no bloquean nada. Activar una = cambiar su `validationActions` de `[Audit]` a `[Deny]`
en un PR revisado y publicar un tag nuevo.

Son `ValidatingPolicy` (`policies.kyverno.io/v1`, reglas en CEL): Kyverno 1.20 (chart 3.10.0) ya no ejecuta las
`ClusterPolicy` de `kyverno.io`. Las reglas de Pods también se revisan en el Deployment, StatefulSet, DaemonSet, Job
o CronJob que los crea (`autogen`), así que el rechazo aparece en el workload. Las `ClusterPolicy` antiguas con los
mismos nombres las borra el Tools Agent en la GP04.
**En `Enforce`:** `adp-allowed-registries`, `adp-cde-hardening`, `adp-workload-identity` y `adp-mesh-security`. Las imágenes de un equipo vienen solo de sus repositorios en Docker Hub,
`roko1987/<equipo>-<app>` (p. ej. `roko1987/d001-api`), como las publica el agente de framework; las dependencias
públicas (postgres, mailpit…) se copian ahí como `roko1987/<equipo>-<nombre>`.

| Política | Qué exige |
|---|---|
| `adp-pod-security-baseline` | Pod Security Standards nivel Baseline (sin privileged, hostNetwork, hostPID, hostPath ni capabilities peligrosas); Restricted más adelante |
| `adp-run-as-non-root` | `runAsNonRoot` y `allowPrivilegeEscalation: false` |
| `adp-require-requests-limits` | `requests` y `limits` de CPU y memoria |
| `adp-disallow-latest-tag` | Tag explícito (o digest) y nunca `latest` |
| `adp-allowed-registries` | **Enforce.** En el namespace `dNNN`, solo `roko1987/dNNN-*` (con o sin `docker.io/`) y el sidecar de Istio (`docker.io/istio/proxyv2`) |
| `adp-require-labels` | Labels `app`, `team`, `owner`, `cost-center` y `env` en los workloads |
| `adp-require-probes` | `livenessProbe` y `readinessProbe` en cargas de larga duración (no en los Pods de un Job; el sidecar `istio-proxy` no cuenta) |
| `adp-disallow-nodeport` | Sin Services `NodePort` (los `LoadBalancer` fuera de `istio-ingress` ya los niega `config/platform/base`) |
| `adp-disallow-default-namespace` | Nada desplegado en `default` |
| `adp-require-pci-scope` | Label `platform.example/pci-scope` con `no-pci`, `pci` o `cde` (el equipo lo declara en el `build.yaml` y lo escribe la GP05) |
| `adp-cde-hardening` | **Enforce**, solo en los pods `cde`: sin token de Kubernetes montado, `readOnlyRootFilesystem`, sin escalamiento, `drop: [ALL]`, no root y nada del nodo (hostNetwork, hostPID, hostIPC, hostPath). El sidecar de Istio no se revisa |
| `adp-workload-identity` | **Enforce**, en los pods clasificados (`pci-scope`): corren con su propia ServiceAccount, de nombre igual a su app (`app.kubernetes.io/name`); nadie usa la identidad de otro servicio |
| `adp-mesh-security` | **Enforce**: AuthorizationPolicy `ALLOW` siempre dice quién (principals o namespaces exactos, sin `*` ni negaciones; solo `ALLOW`/`DENY`) y PeerAuthentication solo `STRICT` |

Istio usa su **CNI** (release `istio-cni`, DaemonSet en cada nodo): los pods con sidecar ya no llevan el contenedor
`istio-init` (root con `NET_ADMIN`/`NET_RAW`), así que cumplen Baseline y non-root. Los pods creados antes del cambio
lo conservan hasta que se recrean (el siguiente despliegue de cada app).

**Zero trust entre servicios:** la identidad de cada servicio es su nombre (ServiceAccount `<app>`) y el acceso solo
lo da el dueño del servicio llamado, con `accepts` en su `build.yaml` (nombres, revisados por PR). La GP05 escribe en
gitops, por servicio, la AuthorizationPolicy (solo esas identidades y, si tiene rutas y no es `cde`, el gateway), la
NetworkPolicy equivalente y la PeerAuthentication `STRICT`. El nivel PCI nunca da acceso: subirlo solo endurece el
servicio. Las reglas 12 y 13 impiden usar la identidad de otro servicio, abrir todo o debilitar el mTLS.

Antes de pasar una política a `Enforce`, revisar sus PolicyReports en los clústeres: lo que incumpla hoy se corrige
o se declara como `PolicyException` en gitops, con dueño y motivo.

## Reglas

- Versiones exactas, nunca rangos, solo en `versions/main.tf`. Cambiar una versión = PR revisado + tag nuevo
  `tools-vX.Y.Z`; el Tools Agent lleva la versión a la carpeta de cada clúster del repo gitops mediante PR.
- Lo que elige cada equipo (opcionales marcadas) no se guarda aquí: queda en la carpeta de su clúster en gitops.
- Solo repositorios Helm de la lista `repositories`.
- `workloads` y `version_from` deben coincidir con lo que el chart crea (se comprueba con `helm template`): la
  detección del Tools Agent lee esos recursos con un rol de solo lectura (no lee los Secrets de Helm).
- Sin secretos, rutas locales ni datos de equipos. La configuración de cada clúster vive en el repo gitops.

## Añadir una herramienta

1. Añadir el repositorio (si es nuevo) y la entrada en `tools` de `catalog/tools.yaml`; su versión exacta y
   `required` en `versions/main.tf`.
2. Crear `values/base/<values>.yaml` (y por nube si hace falta).
3. `helm template` del chart con esos values para comprobar `workloads` y `version_from`.
   Si trae recursos de plataforma propios, van en `config/<herramienta>/base/` con su `kustomization.yaml`.
4. PR, revisión y tag `tools-vX.Y.Z`.

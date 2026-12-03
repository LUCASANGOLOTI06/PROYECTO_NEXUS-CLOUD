# ☸️ Kubernetes · Plataforma

Esta carpeta contiene la **configuración del clúster Kubernetes (k3s)** y de los servicios que corren sobre él.

## Clúster

| Nodo | Rol |
|---|---|
| `nex-k8s-1` | Server (control plane) |
| `nex-k8s-2` | Worker |

## Componentes

| Componente | Función |
|---|---|
| **k3s** | Distribución ligera de Kubernetes |
| **Cilium (eBPF)** | Red del clúster y políticas de aislamiento entre aplicaciones |
| **Keycloak** | Login centralizado y control de acceso por cliente (multi-tenant) |
| **Velero** | Copias de seguridad del clúster, guardadas en MinIO |

## Contenido previsto

| Carpeta | Descripción |
|---|---|
| `cilium/` | Instalación y políticas de red |
| `keycloak/` | Despliegue y configuración de clientes |
| `velero/` | Instalación y programación de backups |
| `apps/` | Aplicaciones de prueba de cada cliente |

## Datos

- **Responsable:** Lucas Angoloti
- **Sprints:** 3–5
- **Estado:** ⏳ Pendiente

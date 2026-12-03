# 🖥️ Infraestructura · Proxmox

Esta carpeta contiene el **diseño y el inventario** de las máquinas del proyecto, desplegadas en el Proxmox del centro.

## Máquinas

| Máquina | Tipo | Sistema | vCPU | RAM | Disco | Función |
|---|---|---|---|---|---|---|
| `nex-k8s-1` | VM | Ubuntu Server 26.04 | 2 | 4 GB | 30 GB | Nodo server de Kubernetes |
| `nex-k8s-2` | VM | Ubuntu Server 26.04 | 2 | 4 GB | 30 GB | Nodo worker de Kubernetes |
| `nex-minio` | LXC | Ubuntu 22.04 | 1 | 512 MB | 8 + 30 GB | Almacén de backups |
| `nex-ollama` | LXC | Ubuntu 22.04 | 3 | 4 GB | 20 GB | IA local |

## Decisiones de diseño

- **Kubernetes en VMs:** Cilium y Falco necesitan su propio kernel.
- **MinIO y Ollama en LXC:** no lo necesitan y consumen muchos menos recursos.
- **CPU tipo `host`:** la VM aprovecha todas las capacidades de la CPU real (necesario para eBPF).
- **Sin ballooning ni swap** en los nodos de Kubernetes.

## Contenido

| Archivo | Descripción |
|---|---|
| `inventario.md` | Tabla de máquinas, recursos y roles |

## Datos

- **Responsable:** Carlos Núñez
- **Sprint:** 1
- **Estado:** 🔄 En curso

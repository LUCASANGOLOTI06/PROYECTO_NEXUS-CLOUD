# 🗂️ Inventario de la infraestructura

Máquinas del proyecto Nexus-Cloud desplegadas en el pool `pool-PIASI-NEX` del Proxmox de clase.

## Máquinas

| Máquina | Tipo | VM ID | Sistema | vCPU | RAM | Disco | Rol |
|---|---|---|---|---|---|---|---|
| `nex-k8s-1` | VM | [ ] | Ubuntu Server 26.04 | 2 (host) | 4 GB | 30 GB | Nodo server de Kubernetes |
| `nex-k8s-2` | VM | [ ] | Ubuntu Server 26.04 | 2 (host) | 4 GB | 30 GB | Nodo worker de Kubernetes |
| `nex-minio` | LXC | [ ] | Ubuntu 22.04 | 1 | 512 MB | 8 GB + 30 GB (`/data`) | Almacén de backups (MinIO) |
| `nex-ollama` | LXC | [ ] | Ubuntu 22.04 | 3 | 4 GB | 20 GB | IA local (Ollama) |
| **Total** | | | | **8** | **12,5 GB** | **~120 GB** | |

## Redes

Cada máquina tiene dos interfaces de red:

| Red | Interfaz (VM / LXC) | Direccionamiento | Uso |
|---|---|---|---|
| Red de clase | `ens18` / `eth0` | DHCP | Salida a internet y acceso por SSH desde los equipos del equipo |
| Red del proyecto | `ens19` / `eth1` | IP fija · `10.10.10.0/24` · sin puerta de enlace | Comunicación interna entre las máquinas (Kubernetes, MinIO, Ollama, Ansible) |

| Máquina | IP en la red del proyecto |
|---|---|
| `nex-k8s-1` | `10.10.10.11` |
| `nex-k8s-2` | `10.10.10.12` |
| `nex-minio` | `10.10.10.13` |
| `nex-ollama` | `10.10.10.14` |

## Acceso

- **Usuario de administración:** `nexus` (con `sudo`) en todas las máquinas.
- **Desde los PCs del equipo:** SSH a la IP de la red de clase de cada máquina.
- **Entre máquinas:** SSH por la red del proyecto. `nex-k8s-1` actúa como nodo de administración (Ansible y kubectl).

## Configuración común

- Zona horaria: `Europe/Madrid`.
- VMs: `qemu-guest-agent` instalado y swap desactivada (requisito de Kubernetes).
- Contenedores LXC no privilegiados.

> Este inventario no incluye contraseñas, claves ni las IPs de la red de clase.

*Última actualización: Sprint 1.*

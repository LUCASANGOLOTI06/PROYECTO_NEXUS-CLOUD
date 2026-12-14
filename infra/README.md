# 🖥️ Infraestructura · Proxmox

Diseño e inventario de las máquinas del proyecto Nexus-Cloud, desplegadas en el pool `pool-PIASI-NEX` del Proxmox de clase.

- **Responsable:** Carlos Núñez
- **Sprint:** 1
- **Estado:** ✅ Completado

## Máquinas

| Máquina | Tipo | VM ID | Sistema | vCPU | RAM | Disco | Rol |
|---|---|---|---|---|---|---|---|
| `nex-k8s-1` | VM | 150 | Ubuntu Server 26.04 | 2 (host) | 4 GB | 30 GB | Nodo server de Kubernetes |
| `nex-k8s-2` | VM | 151 | Ubuntu Server 26.04 | 2 (host) | 4 GB | 30 GB | Nodo worker de Kubernetes |
| `nex-minio` | LXC | 162 | Ubuntu 22.04 | 1 | 512 MB | 8 GB + 30 GB (`/data`) | Almacén de backups (MinIO) |
| `nex-ollama` | LXC | 163 | Ubuntu 22.04 | 3 | 4 GB | 20 GB | IA local (Ollama) |
| **Total** | | | | **8** | **12,5 GB** | **~120 GB** | |

## Redes

Cada máquina tiene dos interfaces de red:

| Red | Interfaz (VM / LXC) | Direccionamiento | Uso |
|---|---|---|---|
| Red de clase | `ens18` / `eth0` | DHCP | Salida a internet y acceso por SSH desde los PCs del equipo |
| Red del proyecto | `ens19` / `eth1` | IP fija · `10.10.10.0/24` · sin puerta de enlace | Comunicación interna (Kubernetes, MinIO, Ollama, Ansible) |

| Máquina | IP en la red del proyecto |
|---|---|
| `nex-k8s-1` | `10.10.10.11` |
| `nex-k8s-2` | `10.10.10.12` |
| `nex-minio` | `10.10.10.13` |
| `nex-ollama` | `10.10.10.14` |

## Decisiones de diseño

- **Kubernetes en VMs:** Cilium (eBPF) y Falco necesitan su propio kernel.
- **MinIO y Ollama en LXC:** no lo necesitan y consumen muchos menos recursos que una VM.
- **Contenedores no privilegiados:** el root del contenedor no tiene privilegios sobre el host.
- **CPU tipo `host`:** la VM aprovecha todas las capacidades de la CPU real, necesario para eBPF.
- **Sin ballooning ni swap** en los nodos de Kubernetes.
- **Red de clase por DHCP:** evita conflictos de IP con otros equipos del aula.
- **Red del proyecto con IP fija:** los servicios internos necesitan direcciones que no cambien.

## Acceso

- **Usuario de administración:** `nexus` (con `sudo`) en todas las máquinas.
- **Desde los PCs del equipo:** SSH a la IP de la red de clase de cada máquina.
- **Entre máquinas:** SSH por la red del proyecto. `nex-k8s-1` es el nodo de administración (Ansible y kubectl).

> Este documento no incluye contraseñas, claves ni las IPs de la red de clase.

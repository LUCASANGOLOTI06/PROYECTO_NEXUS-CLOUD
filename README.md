<div align="center">

# ☁️ Project Nexus-Cloud

**Plataforma Cloud Soberana y Autónoma**

*Una nube privada que se vigila sola y reacciona ante ataques.*

![Estado](https://img.shields.io/badge/estado-Sprint%201%20en%20curso-0E7FB8)
![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-k3s-326CE5?logo=kubernetes&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-automatización-EE0000?logo=ansible&logoColor=white)
![Open Source](https://img.shields.io/badge/licencias-0%20€-34D399)

Proyecto Intermodular · 2º ASIR · CPIFP Alan Turing

</div>

---

## 📌 ¿Qué es Nexus-Cloud?

Nexus-Cloud es una **nube privada** desplegada sobre Proxmox VE, construida íntegramente con tecnologías open source. Ofrece una plataforma de contenedores basada en Kubernetes, con la red aislada a nivel de kernel (eBPF), acceso centralizado para varios clientes y un sistema de **detección y respuesta automática ante ataques** apoyado en una IA local.

**El flujo clave del proyecto:**

```
Ataque  →  Falco lo detecta  →  La IA (Ollama) lo analiza  →  Cilium aísla el pod  →  Aviso al administrador
```

Y si algo se pierde, **Velero** lo restaura desde las copias guardadas en **MinIO**.

---

## 👥 Equipo

| Integrante | Rol | Responsabilidades |
|---|---|---|
| **Carlos Núñez** | Infraestructura | Proxmox, máquinas virtuales y LXC, Ansible, MinIO |
| **Lucas Angoloti** | Plataforma y redes | Kubernetes (k3s), Cilium/eBPF, Keycloak, Velero |
| **Dani García** | IA y seguridad | Prometheus, Grafana, Falco, Ollama, respuesta automática |

---

## 🏗️ Arquitectura

```mermaid
flowchart LR
    U["👤 Usuarios y administrador"] -->|login| KC

    subgraph PVE["Proxmox de clase · pool-PIASI-NEX"]
        subgraph K8S["Clúster Kubernetes (k3s)"]
            N1["VM k8s-1 · server"]
            N2["VM k8s-2 · worker"]
            KC["Keycloak"]
            CIL["Cilium (eBPF)"]
            FAL["Falco"]
            MON["Prometheus + Grafana"]
            VEL["Velero"]
            RESP["Script de respuesta"]
        end
        OLL["LXC Ollama · IA local"]
        MIN["LXC MinIO · backups S3"]
    end

    FAL -->|alerta| RESP
    RESP -->|analiza| OLL
    RESP -->|aísla el pod| CIL
    VEL -->|copias| MIN
    MON -.->|métricas| K8S
```

### Máquinas

| Máquina | Tipo | Sistema | vCPU | RAM | Disco | Función |
|---|---|---|---|---|---|---|
| `nex-k8s-1` | VM | Ubuntu Server 26.04 | 2 | 4 GB | 30 GB | Nodo server de Kubernetes |
| `nex-k8s-2` | VM | Ubuntu Server 26.04 | 2 | 4 GB | 30 GB | Nodo worker de Kubernetes |
| `nex-minio` | LXC | Ubuntu 22.04 | 1 | 512 MB | 8 + 30 GB | Almacén de backups |
| `nex-ollama` | LXC | Ubuntu 22.04 | 3 | 4 GB | 20 GB | IA local |
| **Total** | | | **8** | **12,5 GB** | **~120 GB** | |

> **¿Por qué VMs y LXC?** Kubernetes va en máquinas virtuales porque Cilium y Falco necesitan su propio kernel. MinIO y Ollama van en contenedores LXC porque no lo necesitan y así consumen muchos menos recursos.

---

## 🧰 Tecnologías

| Capa | Tecnología | Para qué |
|---|---|---|
| Virtualización | **Proxmox VE** | Máquinas virtuales y contenedores LXC |
| Automatización | **Ansible** | Configuración automática de todas las máquinas |
| Orquestación | **Kubernetes (k3s)** | Despliegue y autorreparación de aplicaciones |
| Red y seguridad | **Cilium (eBPF)** | Políticas de red y aislamiento entre aplicaciones |
| Identidad | **Keycloak** | Login centralizado y control de acceso por cliente |
| Observabilidad | **Prometheus + Grafana** | Métricas y paneles de monitorización |
| Detección | **Falco** | Detección de amenazas dentro de los contenedores |
| IA | **Ollama** | Modelo de lenguaje local que analiza las alertas |
| Backup | **Velero + MinIO** | Copias de seguridad y recuperación ante desastres |

---

## 🎯 Objetivos SMART

1. **Infraestructura:** desplegar y configurar con Ansible las 4 máquinas en menos de 30 minutos, antes del sprint 3.
2. **Plataforma:** clúster k3s de 2 nodos con Cilium y Keycloak, con 2 clientes de prueba aislados entre sí, antes del sprint 5.
3. **Detección y respuesta:** ante un ataque simulado, aislar el pod en menos de 60 segundos y avisar al administrador, en 3 pruebas seguidas, antes del sprint 8.
4. **Recuperación:** restaurar con Velero un espacio de nombres borrado en menos de 10 minutos, antes de la entrega final.

---

## 🗓️ Planificación

Metodología ágil con **sprints de 2 semanas** (10 sprints en total), organizada en un tablero Kanban de **Trello**.

| Hito | Sprints | Fecha aprox. | Contenido | Estado |
|---|---|---|---|---|
| 🧱 Prototipo | 1–3 | Finales de enero | Infraestructura lista y clúster k3s funcionando | 🔄 En curso |
| 🔐 Incremento 1 | 4–5 | Mediados de febrero | Red aislada con Cilium y accesos con Keycloak | ⏳ Pendiente |
| 🤖 Incremento 2 | 6–8 | Mediados de abril | Monitorización, Falco e IA con respuesta automática | ⏳ Pendiente |
| 🚀 Entrega final | 9–10 | Mayo | Backups con Velero, pruebas, documentación y defensa | ⏳ Pendiente |

### Progreso del Sprint 1

- [ ] Crear la VM `nex-k8s-1`
- [ ] Crear la VM `nex-k8s-2`
- [ ] Crear el LXC `nex-minio`
- [ ] Crear el LXC `nex-ollama`
- [ ] Verificar la red y el acceso por SSH
- [ ] Documentar el inventario

---

## 📁 Estructura del repositorio

```
nexus-cloud/
├── docs/           # Documentación por sprint y capturas de pantalla
│   └── sprint1/
├── infra/          # Diseño e inventario de la infraestructura
├── ansible/        # Playbooks de configuración de las máquinas
├── kubernetes/     # Manifiestos y configuración del clúster
├── aiops/          # Script de respuesta automática e integración con la IA
└── README.md
```

---

## 📚 Documentación

| Documento | Descripción |
|---|---|
| [Sprint 1 · Infraestructura](docs/sprint1/) | Creación de las VMs y los LXC en Proxmox, paso a paso |
| [Inventario](infra/inventario.md) | Máquinas, recursos y roles |

---

## ⚠️ Seguridad del repositorio

Este repositorio **no contiene contraseñas, claves privadas, tokens ni direcciones internas**. Los secretos se gestionan fuera de Git.

---

<div align="center">

**Project Nexus-Cloud** · Proyecto educativo · CPIFP Alan Turing · 2º ASIR · 2026–2027

</div>

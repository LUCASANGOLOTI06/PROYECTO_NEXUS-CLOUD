<div align="center">

<img src="docs/img/banner.svg" alt="Project Nexus-Cloud · Plataforma Cloud Soberana y Autónoma" width="100%">

*Una nube privada que se vigila sola y reacciona ante ataques.*

![Estado](https://img.shields.io/badge/estado-Sprint%201%20en%20curso-0E7FB8)
![Open Source](https://img.shields.io/badge/licencias-0%20€-34D399)

**Infraestructura**

![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?logo=proxmox&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-E95420?logo=ubuntu&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?logo=minio&logoColor=white)

**Plataforma y redes**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![k3s](https://img.shields.io/badge/k3s-FFC61C?logo=k3s&logoColor=black)
![Cilium](https://img.shields.io/badge/Cilium_(eBPF)-F8C517?logo=cilium&logoColor=black)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?logo=keycloak&logoColor=white)
![Velero](https://img.shields.io/badge/Velero-1E6FA8)

**IA, observabilidad y seguridad**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Falco](https://img.shields.io/badge/Falco-00AEC7?logo=falco&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white)

**Gestión del proyecto**

![Trello](https://img.shields.io/badge/Trello-0052CC?logo=trello&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)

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
├── README.md
├── .gitignore                                   # Evita subir secretos y archivos temporales
│
├── docs/                                        # Documentación técnica centralizada
│   ├── README.md
│   ├── Nexus-Cloud_Documentacion_Tecnica.docx   # Documento central (Word, editable)
│   ├── Nexus-Cloud_Documentacion_Tecnica.pdf    # Copia en PDF para leer en GitHub
│   ├── img/                                     # Banner y logo del README
│   └── capturas/                                # Capturas de pantalla, una carpeta por sprint
│       ├── sprint1/                             # Infraestructura en Proxmox
│       ├── sprint2/                             # Automatización con Ansible
│       ├── sprint3/                             # Clúster Kubernetes (k3s)
│       ├── sprint4/                             # Red y políticas con Cilium
│       ├── sprint5/                             # Identidad con Keycloak
│       ├── sprint6/                             # Monitorización con Prometheus y Grafana
│       ├── sprint7/                             # Detección con Falco
│       ├── sprint8/                             # IA y respuesta automática
│       ├── sprint9/                             # Backups con Velero y MinIO
│       └── sprint10/                            # Pruebas finales y defensa
│
├── infra/                                       # Diseño e inventario de la infraestructura
│   ├── README.md
│   └── inventario.md
│
├── ansible/                                     # Playbooks de configuración de las máquinas
│   └── README.md
│
├── kubernetes/                                  # Configuración del clúster: Cilium, Keycloak y Velero
│   └── README.md
│
└── aiops/                                       # Respuesta automática e integración con la IA
    └── README.md
```

> Las capturas se nombran `S<sprint>-<número>-descripcion.png` (por ejemplo, `docs/capturas/sprint1/S1-04-cpu-host.png`), con la misma numeración que en la documentación.

---

## 📚 Documentación

| Documento | Descripción |
|---|---|
| [Documentación técnica (PDF)](docs/Nexus-Cloud_Documentacion_Tecnica.pdf) | Documento central del proyecto, sprint a sprint |
| [Documentación técnica (Word)](docs/Nexus-Cloud_Documentacion_Tecnica.docx) | Versión editable del mismo documento |
| [Inventario](infra/inventario.md) | Máquinas, recursos y roles |

---

## ⚠️ Seguridad del repositorio

Este repositorio **no contiene contraseñas, claves privadas, tokens ni direcciones internas**. Los secretos se gestionan fuera de Git.

---

<div align="center">

**Project Nexus-Cloud** · Proyecto educativo · CPIFP Alan Turing · 2º ASIR · 2026–2027

</div>

# ⚙️ Ansible · Configuración automática

Esta carpeta contiene los **playbooks de Ansible** que configuran automáticamente todas las máquinas del proyecto, para no tener que hacerlo a mano en cada una.

## Qué automatiza

| Bloque | Tareas |
|---|---|
| Base | Actualizaciones, zona horaria, usuario `nexus` y claves SSH |
| Seguridad | Endurecimiento de SSH, cortafuegos y actualizaciones automáticas |
| Nodos de Kubernetes | Desactivar la swap y preparar los módulos del kernel |

## Contenido previsto

| Elemento | Descripción |
|---|---|
| `inventory.example.ini` | Plantilla del inventario de máquinas (sin IPs reales) |
| `site.yml` | Playbook principal que lanza toda la configuración |
| `roles/` | Tareas organizadas por bloques |

> El inventario real, con las IPs, **no se sube al repositorio**.

## Objetivo SMART relacionado

Desplegar y configurar las 4 máquinas del proyecto en **menos de 30 minutos**.

## Datos

- **Responsable:** Carlos Núñez
- **Sprints:** 2–3
- **Estado:** ⏳ Pendiente

# 🤖 AIOps · Detección y respuesta automática

Esta carpeta contiene el sistema que **detecta ataques y reacciona solo**, apoyado en una IA local.

## Cómo funciona

1. **Falco** detecta un comportamiento sospechoso dentro de un contenedor.
2. El **script de respuesta** recibe la alerta y se la envía a **Ollama** (IA local).
3. La IA **clasifica la alerta** (tipo de ataque y gravedad) y recomienda una acción.
4. El script aplica solo **acciones predefinidas**: aislar el pod con Cilium y avisar al administrador.

> La IA nunca ejecuta comandos por su cuenta: solo clasifica. Las acciones están definidas de antemano.

## Contenido previsto

| Elemento | Descripción |
|---|---|
| Script de respuesta | Recibe las alertas de Falco y aplica las contramedidas |
| Configuración de Ollama | Modelo utilizado y prompt de análisis |
| Reglas de Falco | Reglas personalizadas para el proyecto |
| Pruebas | Ataques simulados para validar la respuesta |

## Datos

- **Responsable:** Dani García
- **Tecnologías:** Falco, Ollama, Cilium, Prometheus, Grafana
- **Sprints:** 6–8
- **Estado:** ⏳ Pendiente

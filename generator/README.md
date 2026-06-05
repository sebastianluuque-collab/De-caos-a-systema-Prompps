# Generator - Cerebro Operativo Personal

Esta carpeta documenta como el Sistema 1 pasa de organizar ideas a generar un sistema operativo personal completo.

## Flujo

```text
1. Lluvia de ideas
2. Extraccion
3. Organizacion operativa
4. Validacion humana
5. Generacion del cerebro operativo personal
```

## Resultado

Una carpeta que el usuario puede usar como su sistema de informacion personal:

- memoria
- proyectos
- tareas
- decisiones
- prompts
- agentes
- skills
- revisiones

## Enfoque AI-agnostico

El sistema generado no debe depender de una sola IA. Debe funcionar con cualquier modelo/agente que pueda leer archivos Markdown y seguir instrucciones.

Por eso se usa:

- `AGENTS.md` como instruccion neutral
- `CLAUDE.md` como adaptador opcional
- Markdown como memoria portable
- carpetas simples
- agentes/skills como especificaciones legibles

## Plugin base

El plugin `Desarrollador de cerebros y sistemas claude` sirve como referencia avanzada, pero no se copia completo por defecto. Ver `plugin-base-reference.md`.

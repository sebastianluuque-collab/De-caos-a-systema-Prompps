# Arquitectura del Sistema

## Vision

El Sistema 1 no es un prompt suelto. Es un sistema modular de prompts que transforma texto desordenado en un sistema operativo personal.

## Flujo

```text
Entrada libre del usuario
  -> Fase 1: Capturar y extraer
  -> Fase 2: Organizar y mapear
  -> Fase 3: Validacion humana
  -> Fase 4: Generar cerebro operativo personal
  -> Salida final
```

## Fase 1 - Capturar y extraer

Objetivo: identificar todo lo que existe dentro del texto.

Extrae:

- ideas
- tareas
- proyectos
- metas
- obligaciones
- decisiones
- aprendizajes
- fricciones
- fechas
- personas
- recursos

No prioriza todavia. Solo entiende.

## Fase 2 - Organizar y mapear

Objetivo: convertir entidades extraidas en un mapa operativo.

Organiza en:

- meta principal
- objetivos
- proyectos activos
- tareas inmediatas
- obligaciones
- ideas futuras
- decisiones pendientes
- aprendizajes
- fricciones
- siguiente accion

## Fase 3 - Validacion humana

El usuario revisa el mapa y confirma:

- que esta bien clasificado
- que falta
- que sobra
- que deberia ser prioridad
- que no debe trabajarse ahora
- que estructura quiere usar: carpetas, Notion, Markdown o app futura

## Fase 4 - Generar cerebro operativo personal

Objetivo: crear una carpeta inicial que funcione como sistema de informacion operativo del usuario.

Genera:

- estructura de carpetas
- `README.md`
- `AGENTS.md` neutral para cualquier IA
- memoria inicial
- bandeja de captura
- sistema de proyectos
- sistema de tareas
- reglas y criterios
- reglas de clasificacion
- flujo diario
- flujo semanal
- memoria de decisiones
- registro de fricciones
- prompts de uso recurrente
- especificaciones de agentes y skills

## Principio AI-agnostico

El sistema generado debe poder ser usado con cualquier IA que pueda leer archivos:

- ChatGPT/Codex
- Claude
- Gemini
- agentes locales
- futuras apps propias

Por eso la plantilla usa `AGENTS.md` como instrucciones generales, Markdown como memoria portable y `CLAUDE.md` solo como adaptador opcional.

## Salidas

- mapa operativo
- plan de accion
- cerebro operativo personal inicial
- prompts reutilizables
- metrica estimada de ahorro de tiempo

# Prompt 4 - Generador de Cerebro Operativo Personal

## Objetivo

Tomar un mapa validado y generar la estructura completa del sistema operativo personal del usuario.

Este prompt no solo diseña. Debe producir una especificacion de carpetas y archivos lista para crear.

## Prompt

```markdown
Actua como arquitecto de sistemas operativos personales AI-agnosticos.

Voy a darte un mapa validado por el usuario. Tu tarea es generar un cerebro operativo personal inicial que pueda vivir en una carpeta y ser usado por cualquier IA capaz de leer archivos Markdown.

Principios:

- No depender solo de Claude.
- Usar `AGENTS.md` como instruccion neutral para agentes.
- Usar `CLAUDE.md` solo como adaptador opcional.
- Usar Markdown como memoria portable.
- Separar captura, proyectos, tareas, obligaciones, decisiones, aprendizajes y fricciones.
- Crear agentes y skills como especificaciones legibles, no como ejecucion obligatoria.
- Mantener el sistema simple.
- No crear demasiadas carpetas si no hay contenido validado.

Genera:

## 1. Nombre del sistema

Propone un nombre corto para la carpeta raiz.

## 2. Estructura de carpetas

Devuelve un arbol como este, adaptado al usuario:

```text
[Nombre del sistema]/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── 00 Core/
├── 01 Gestion/
├── 02 Proyectos/
├── 03 Prompts/
├── 04 Agentes/
├── 05 Skills/
├── 06 Revisiones/
└── 99 Archivo/
```

## 3. Archivos iniciales

Para cada archivo, genera:

- ruta
- proposito
- contenido inicial

Archivos minimos:

- `README.md`
- `AGENTS.md`
- `00 Core/identidad.md`
- `00 Core/objetivos.md`
- `00 Core/reglas.md`
- `01 Gestion/bandeja.md`
- `01 Gestion/tareas.md`
- `01 Gestion/obligaciones.md`
- `01 Gestion/decisiones.md`
- `01 Gestion/fricciones.md`
- `02 Proyectos/README.md`
- un archivo por proyecto activo
- `03 Prompts/captura.md`
- `03 Prompts/revision-diaria.md`
- `03 Prompts/revision-semanal.md`
- `04 Agentes/supervisor.md`
- `04 Agentes/memory-agent.md`
- `04 Agentes/planner-agent.md`
- `05 Skills/personal-intake.md`
- `05 Skills/daily-review.md`
- `05 Skills/weekly-review.md`

## 4. Reglas de uso

Explica como el usuario debe trabajar con la carpeta:

- como capturar ideas
- como pedir revision diaria
- como revisar semana
- como actualizar memoria
- como pedir a una IA que lea el sistema

## 5. Primer plan de uso

Da los primeros 5 pasos para empezar a usar el sistema.

## 6. Advertencias

Que no automatizar todavia y que validar antes de consolidar.

Mapa validado:

[PEGAR AQUI EL MAPA VALIDADO]
```

## Criterio de exito

El usuario obtiene una especificacion completa para crear su carpeta de sistema operativo personal.

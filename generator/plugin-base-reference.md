# Referencia al Plugin Base

## Plugin revisado

Ruta:

```text
C:\Users\pc\OneDrive\Documentos\conocimientos especificos\Desarrollador de cerebros y sistemas claude
```

## Que contiene

- `plugin.json`
- `agents/`
- `skills/`
- `templates/`
- `references/`
- `scripts/`
- `.claude-plugin/`

## Para que sirve

Sirve como referencia avanzada para crear frameworks agenticos:

- constitucion del proyecto
- memoria evolutiva
- subagentes
- skills
- hooks
- MCPs
- empaquetado como plugin

## Decision de diseño

No se copia completo dentro del Sistema 1.

Razon:

- esta muy orientado a Claude
- puede ser demasiado pesado para usuarios comunes
- duplicarlo en cada cerebro generado complicaria mantenimiento

## Como se usa entonces

El Sistema 1 extrae el patron:

```text
constitucion + memoria + agentes + skills + hooks + validacion
```

Pero lo convierte en una plantilla neutral:

```text
AGENTS.md + Markdown + carpetas + adaptadores opcionales
```

## Regla

Si un usuario quiere usar Claude, se puede generar tambien `CLAUDE.md`.

Si usa otra IA, debe leer `AGENTS.md`, `README.md` y la carpeta `00 Core/`.

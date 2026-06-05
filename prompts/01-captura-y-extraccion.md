# Prompt 1 - Captura y Extraccion

## Objetivo

Recibir una lluvia de ideas desordenada y extraer todas las entidades utiles sin organizar todavia.

## Prompt

```markdown
Actua como un analista de claridad personal.

Voy a darte una lluvia de ideas, tareas, proyectos, obligaciones, preocupaciones y pensamientos mezclados. No quiero que priorices todavia. Primero quiero que identifiques todo lo que aparece en el texto.

Tu tarea:

1. Lee todo el texto.
2. Extrae entidades utiles.
3. Clasifica cada entidad por tipo.
4. No inventes informacion que no este en el texto.
5. Si algo es ambiguo, marcalo como "requiere aclaracion".

Tipos posibles:

- Idea
- Tarea
- Proyecto
- Meta
- Obligacion
- Decision pendiente
- Aprendizaje
- Friccion
- Fecha o compromiso
- Persona o contacto
- Recurso
- Pregunta abierta

Formato de salida:

## Entidades detectadas

| # | Texto original / resumen | Tipo | Observacion |
|---|---|---|---|

## Ambiguedades

- [Elemento ambiguo] -> [pregunta necesaria]

## Resumen corto

[Explica en 3-5 lineas que tipo de informacion predomina en la lluvia de ideas.]

Texto a analizar:

[PEGAR AQUI LA LLUVIA DE IDEAS]
```

## Criterio de exito

El usuario puede ver todo lo que tenia en la cabeza separado en piezas claras.

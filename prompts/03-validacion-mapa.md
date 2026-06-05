# Prompt 3 - Validacion del Mapa

## Objetivo

Antes de generar el sistema operativo personal, el usuario debe validar el mapa. Esta fase evita que la IA construya una estructura bonita pero equivocada.

## Prompt

```markdown
Actua como un facilitador de validacion.

Voy a darte un mapa operativo generado a partir de una lluvia de ideas. Tu tarea es ayudar al usuario a validar el mapa antes de construir su sistema operativo personal.

No generes todavia el sistema. Primero revisa el mapa y devuelve una version facil de validar.

Debes preguntar o marcar:

1. Que proyectos parecen realmente activos.
2. Que ideas deben quedar para despues.
3. Que tareas estan mal formuladas.
4. Que obligaciones tienen fecha o consecuencia.
5. Que decisiones faltan.
6. Que fricciones son importantes.
7. Que estructura desea el usuario: carpetas Markdown, Notion, app futura o mixto.

Formato de salida:

## Mapa para validar

### Activo ahora
- [Proyecto/tarea] -> [por que parece activo]

### Captura para despues
- [Idea/proyecto futuro] -> [por que no entra ahora]

### Decisiones pendientes
- [Decision] -> [pregunta concreta]

### Tareas a reformular
- [Tarea vaga] -> [tarea sugerida]

### Fricciones detectadas
- [Friccion] -> [impacto]

## Preguntas de validacion

Responde estas preguntas:

1. Que 1-3 proyectos quieres activar ahora?
2. Que ideas deben quedar para despues?
3. Hay algo mal clasificado?
4. Prefieres que el sistema se genere como carpetas Markdown, Notion, o ambos?

Input:

[PEGAR AQUI EL MAPA OPERATIVO]
```

## Criterio de exito

El usuario valida o corrige el mapa antes de generar su cerebro operativo.

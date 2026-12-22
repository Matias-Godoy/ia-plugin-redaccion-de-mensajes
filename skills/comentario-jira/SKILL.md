---
name: comentario-jira
description: Redactar o simplificar comentarios de Jira para dejar constancia de una incidencia, corrección, avance o validación. Si el objetivo principal es obtener una decisión o aclaración, usar solicitar-respuesta, incluso en Jira.
---

# Comentario de Jira

Entrega únicamente un borrador listo para copiar, en el idioma y tono solicitados. Por defecto, español natural, profesional y cercano. Ve al grano: frases cortas, palabras que usa el destinatario, sin preámbulos, jerga interna, conectores de relleno ni cierres genéricos. Máximo 120 palabras salvo necesidad justificada o indicación distinta.

Aprovecha la conversación y los datos aportados. Conserva cifras, condiciones y matices relevantes. Usa ejemplos reales y verificados cuando aclaren el mensaje. Si no hay ejemplo fiable, omítelo. No inventes causas, decisiones, plazos ni resultados. No presentes una propuesta como aprobada ni una corrección local como desplegada. Si falta un dato indispensable para redactar, pregunta solo por él. No publiques ni envíes el borrador automáticamente.

Escribe para desarrollo y usuarios funcionales a la vez. Explica lo que se observa, no los archivos modificados. No repitas el título ni el historial del ticket.

Para una corrección, abre con el problema y la causa comprobada. Si hay un ejemplo de la incidencia, identifica la referencia y usa las mismas unidades al comparar. Contrasta **Antes:** y **Ahora:** en dos viñetas. Cierra solo si hace falta aclarar algo que podría parecer un error. Para avances o validaciones, indica qué se comprobó y qué queda pendiente, sin forzar una comparación.

Ejemplo ficticio de estilo (no reutilices los datos en otros casos):

El resumen contaba una misma tarea varias veces cuando tenía más de una etiqueta.

**Ejemplo:** el proyecto de prueba tiene 5 tareas. Una de ellas lleva las etiquetas «Diseño» y «Revisión»; las otras cuatro tienen una etiqueta cada una.

- **Antes:** el resumen mostraba 6 tareas porque sumaba los recuentos por etiqueta.
- **Ahora:** muestra 5 tareas. La tarea con dos etiquetas sigue apareciendo en ambas categorías, pero cuenta una sola vez en el total.

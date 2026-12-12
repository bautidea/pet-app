# Acuerdos de pet-app

## Producto y forma de trabajo

El dueño necesita encontrar a alguien que cuide temporalmente a su mascota durante una salida de unas horas o un viaje programado. El caso descrito es el de un perro. El cuidador presenta su servicio en un perfil. El dueño puede evaluar lo que ofrece, en qué condiciones y qué experiencias comparten otros usuarios mediante reseñas.

El primer canal es la web. Se evalúa convertirla en una aplicación web progresiva (PWA). El desarrollo avanza en pasos que el usuario pueda seguir y verificar. Cada incorporación al stack debe responder a una necesidad del paso actual. Al explicar una decisión técnica, relacioná la herramienta con la parte del recorrido que hace posible.

El 12 de diciembre de 2026 se acordó que un único ejecutor lleve cada pedido de principio a fin para conservar el contexto entre operaciones. El [flujo de trabajo](../workflow.md) indica cómo aplicar la documentación y seleccionar las skills por tarea.

## Stack de referencia

El 12 de diciembre de 2026 el usuario estableció los [lineamientos originales](../contexto-inicial-me.md) como referencia prioritaria. El [README raíz](../../README.md#stack-tecnológico-previsto) presenta el stack completo. Su validación técnica puede dar lugar a propuestas. Para cambiar una tecnología hace falta la aprobación expresa del usuario. Registrá aquí la fecha, el alcance y el motivo de cada cambio aprobado y conservá el documento original.

El [plan de trabajo](../../docs/plan-de-trabajo.md#decisiones-técnicas-por-entrega) organiza la incorporación progresiva de las herramientas. Queda por elegir entre Supabase Auth y Better Auth, definir cómo integrar Drizzle ORM y Drizzle Kit con el backend en Python y concretar la distribución de los servicios en Railway.

## Decisiones de alcance abiertas

El alcance de la primera funcionalidad, los datos concretos del perfil y el mecanismo por el cual el dueño pasa de evaluar a un cuidador a solicitar el servicio quedan por definir. La búsqueda por fecha que aparece en la auditoría es una sugerencia. Antes de implementar una de estas funciones, resolver las preguntas que condicionen su comportamiento.

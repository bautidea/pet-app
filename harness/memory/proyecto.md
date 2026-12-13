# Acuerdos de pet-app

## Producto y forma de trabajo

El dueño necesita encontrar a alguien que cuide temporalmente a su mascota durante una salida de unas horas o un viaje programado. El caso descrito es el de un perro. El cuidador presenta su servicio en un perfil. El dueño puede evaluar lo que ofrece, en qué condiciones y qué experiencias comparten otros usuarios mediante reseñas.

El primer canal es la web. Se evalúa convertirla en una aplicación web progresiva (PWA). El desarrollo avanza en pasos que el usuario pueda seguir y verificar. Cada incorporación al stack debe responder a una necesidad del paso actual. Al explicar una decisión técnica, relacioná la herramienta con la parte del recorrido que hace posible.

El 12 de diciembre de 2026 se acordó que un único ejecutor lleve cada pedido de principio a fin para conservar el contexto entre operaciones. El [flujo de trabajo](../../../general-harness/workflow.md) indica cómo aplicar la documentación y seleccionar las skills por tarea.

El 13 de diciembre de 2026 se aprobó utilizar la copia hermana `general-harness`. El stack, el plan, las guías de área y la memoria del proyecto siguen en pet-app.

## Plan de desarrollo acordado

El 12 de diciembre de 2026 el usuario aprobó el [plan completo de desarrollo](../../docs/plan-de-trabajo.md). Sus seis secciones son la referencia para las próximas sesiones.

1. [Investigación y referentes](../../docs/plan-de-trabajo.md#1-cómo-desarrollan-aplicaciones-los-profesionales).
2. [Desarrollo por cortes verticales](../../docs/plan-de-trabajo.md#2-frontend-primero-o-backend-primero).
3. [Evaluación del stack](../../docs/plan-de-trabajo.md#3-investigación-y-evaluación-del-stack).
4. [Roadmap de diez etapas](../../docs/plan-de-trabajo.md#4-roadmap-de-desarrollo).
5. [Método de trabajo y aprendizaje](../../docs/plan-de-trabajo.md#5-cómo-vamos-a-trabajar-durante-el-desarrollo).
6. [Punto de partida y alcance del MVP](../../docs/plan-de-trabajo.md#6-por-dónde-empezamos).

Revisar el plan con el usuario a medida que se prueben las funcionalidades. Las hipótesis de producto y las alternativas tecnológicas indicadas como pendientes requieren una decisión específica.

## Stack de referencia

El 12 de diciembre de 2026 el usuario estableció los [lineamientos originales](../contexto-inicial-me.md) como referencia prioritaria. El [README raíz](../../README.md#stack-tecnológico-previsto) presenta el stack completo. Su validación técnica puede dar lugar a propuestas. Para cambiar una tecnología hace falta la aprobación expresa del usuario. Registrá aquí la fecha, el alcance y el motivo de cada cambio aprobado y conservá el documento original.

El [plan de trabajo](../../docs/plan-de-trabajo.md#decisiones-técnicas-por-entrega) organiza la incorporación progresiva de las herramientas. Queda por elegir entre Supabase Auth y Better Auth, definir cómo integrar Drizzle ORM y Drizzle Kit con el backend en Python y concretar la distribución de los servicios en Railway.

## Decisiones de alcance abiertas

Falta definir la modalidad inicial de cuidado, dónde se presta, qué datos permiten elegir entre dos perfiles y cómo se solicita el servicio. El cuidado por horas en casa del cuidador, la respuesta dentro de la web y la búsqueda por fecha siguen siendo propuestas.

# Acuerdos de pet-app

## Producto y forma de trabajo

El dueño busca a alguien que pasee a su perro o cuide temporalmente a su mascota. El cuidador presenta su servicio en un perfil. El dueño puede evaluar lo que ofrece, en qué condiciones y qué experiencias comparten otros usuarios mediante reseñas.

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

**18 de diciembre de 2026 · Persistencia del MVP.** El usuario aprobó reemplazar Drizzle ORM y Drizzle Kit por SQLAlchemy 2.0 y Alembic para mantener las consultas y las migraciones en Python. FastAPI usará Psycopg 3 en modo asíncrono y el pool de SQLAlchemy. Se prioriza Direct Connection a Supabase Postgres con IPv6 saliente en Railway. Session Pooler queda como alternativa para redes IPv4 sin acceso directo. El [plan de persistencia](../../docs/plan-de-trabajo.md#persistencia-del-mvp) detalla la implementación en la etapa 5 y la verificación del despliegue en la etapa 6.

Queda por elegir entre Supabase Auth y Better Auth y concretar la distribución de los servicios en Railway.

## Modelo de servicio acordado

El 21 de diciembre de 2026 el usuario definió el [modelo de servicio](../../docs/plan-de-trabajo.md#modelo-de-servicio). El piloto comienza con paseos de perros en Bahía Blanca, con retiro opcional según cobertura y solicitudes dentro de la web sin pagos. La ciudad inicial debe poder ampliarse a otras localidades. El cuidado por horas en casa del cuidador será la siguiente modalidad. Las estadías más largas, el cuidado en casa del dueño, otras especies y el modelo transaccional quedan fuera del piloto.

El mismo día el usuario acordó los [perfiles y las condiciones del paseo](../../docs/plan-de-trabajo.md#perfiles-y-condiciones-del-paseo). Una cuenta permite ambos roles. El perfil único del dueño reúne las fichas de sus mascotas. El paseador define su oferta individual o grupal y puede combinar retiro y devolución a domicilio con puntos de encuentro según el recorrido. El dueño elige entre las opciones ofrecidas. Los pedidos puntuales pueden ser inmediatos o programados. La recurrencia queda para después.

El 21 de diciembre de 2026 el usuario confirmó [paseos individuales y grupales, selección de mascotas y reservas](../../docs/plan-de-trabajo.md#solicitudes-y-cupos) desde el MVP. La aceptación compromete cupos por mascota y permite coordinar el servicio. Otros perros del mismo dueño pueden tener paseos simultáneos. La lista de mascotas reservadas o en paseo enlaza a sus fichas con [visibilidad diferenciada](../../docs/plan-de-trabajo.md#visibilidad-de-los-perfiles). El perfil público del cuidador es reducido. Ver [seguimiento deseado y pagos futuros](../../docs/plan-de-trabajo.md#coordinación-y-pagos).

## Decisiones de alcance abiertas

Falta precisar la exclusividad del paseo individual, capacidad, horarios, solicitudes sin cupo suficiente, cancelaciones, campos públicos, cobertura, búsqueda, encuentro, seguimiento y criterio de cierre de la primera prueba.

# Backend de pet-app

El backend será el servicio que responda a las consultas de la web y controle qué datos puede ver cada persona. La primera operación propuesta es consultar la información pública de un cuidador.

## Consulta de un perfil

Cuando el dueño abra un perfil, el [frontend](../frontend/README.md) pedirá los datos del cuidador a la API, la interfaz que comunica el navegador con el servidor. El plan propone que el servicio busque el perfil solicitado entre dos ejemplos ficticios y, en una segunda etapa, lo consulte en una base de prueba.

Antes de implementar la consulta hay que acordar qué campos son públicos. Para comprobar la privacidad se revisará la respuesta que recibe el navegador. Un dato privado queda expuesto si el servidor lo envía, aunque la pantalla lo oculte.

## Criterios para la primera entrega

| Caso | Qué verificar |
| --- | --- |
| El perfil existe. | La respuesta incluye las condiciones públicas acordadas para ese cuidador. |
| El perfil no existe. | El cliente puede distinguir ese resultado de una falla del servicio y ofrecer volver al listado. |
| Cambia una condición en la base. | Al recargar el perfil se ve el nuevo valor y el cambio persiste después de reiniciar el servidor. |

## Estado del desarrollo

El servicio y las migraciones están pendientes de implementación. El [stack previsto](../README.md#stack-tecnológico-previsto) incluye Python con FastAPI, Supabase Postgres, Drizzle ORM y Drizzle Kit. Antes de la primera migración queda por definir cómo integrar Drizzle ORM con el servicio en Python y desde dónde ejecutar Drizzle Kit.

El [plan técnico](../docs/plan-de-trabajo.md#decisiones-técnicas-por-entrega) organiza las decisiones por entrega. La [guía de backend](AGENTS.md) reúne los criterios para validar entradas, comprobar permisos y probar la persistencia.

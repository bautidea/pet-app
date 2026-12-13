# Backend de pet-app

Aplicá las [instrucciones de la raíz](../AGENTS.md) al trabajo dentro de `backend/`. Partí de la operación solicitada por el dueño o el cuidador. Identificá qué datos recibe el servicio, qué regla decide el resultado y qué puede devolver o modificar la persona que hace la solicitud.

## API y reglas de negocio

Consultá las [skills por tarea](../../general-harness/skills-por-tarea.md) al pasar de definir el contrato a implementar una consulta o escribir pruebas. Para una regla de negocio que se resuelve en memoria, aplicá las condiciones de código y las propias del lenguaje utilizado.

- Para los contratos de pet-app, partí de REST. Si cambia una ruta, definí el método, los datos de entrada, la respuesta y el error que debe reconocer el cliente. Revisá el uso de ese contrato en el [frontend](../frontend/AGENTS.md#integración-y-verificación). Incluí filtros o paginación cuando el caso de uso los requiera.
- Validá entradas HTTP y respuestas de servicios externos en el punto donde ingresan. Mantené la regla de negocio comprobable por separado del manejo de HTTP. En Python, anotá los tipos de las funciones públicas. Si se usa FastAPI con E/S asíncrona, elegí clientes compatibles para evitar bloquear otras solicitudes.
- Para operaciones restringidas, obtené la identidad de la sesión validada y comprobá el permiso sobre el recurso. Por ejemplo, si una tarea permite editar el perfil propio, verificá también qué ocurre al intentar editar el de otro cuidador. La elección del proveedor de autenticación sigue en los [acuerdos del proyecto](../harness/memory/proyecto.md).

## Persistencia y pruebas

Antes del primer cambio de esquema en Supabase Postgres, consultá los [acuerdos técnicos](../harness/memory/proyecto.md#stack-de-referencia) sobre la integración de Drizzle ORM con Python y la ejecución de Drizzle Kit. Si falta una decisión necesaria para la tarea, aplicá `grill-with-docs`. Conservá un único historial de migraciones con Drizzle Kit. Revisá el cambio generado y probalo sobre una base aislada con datos representativos de la versión anterior cuando existan.

Para una regla de dominio, verificá el resultado con entradas concretas y sin depender de la red. Para un endpoint, comprobá una solicitud válida y el rechazo relevante a través de HTTP. Si la garantía depende de una restricción o un permiso de PostgreSQL, comprobala con la base de pruebas y el rol correspondiente. Registrá qué caso pasó y qué quedó pendiente si el servicio todavía no se puede ejecutar.

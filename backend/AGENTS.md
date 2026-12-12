# Backend de pet-app

Aplicá las [instrucciones de la raíz](../AGENTS.md) al trabajo dentro de `backend/`. Partí de la operación solicitada por el dueño o el cuidador. Identificá qué datos recibe el servicio, qué regla decide el resultado y qué puede devolver o modificar la persona que hace la solicitud.

## API y reglas de negocio

Consultá la fila **Backend** de la [distribución por agente](../harness/skills-por-agente.md#perfiles-y-skills-de-especialidad). Al definir una ruta aplicá `api-design-principles`, al cambiar una consulta PostgreSQL aplicá `supabase-postgres-best-practices` y al escribir sus pruebas con pytest aplicá `python-testing-patterns`. Las skills de Better Auth requieren que se haya elegido ese proveedor.

- Si cambia una ruta, acordá con [frontend](../frontend/AGENTS.md) el método, los datos de entrada, la respuesta y el error que debe reconocer el cliente. Incluí filtros o paginación cuando el caso de uso los requiera.
- Validá entradas HTTP y respuestas de servicios externos en el punto donde ingresan. Mantené la regla de negocio comprobable por separado del manejo de HTTP. Si se adopta Python, anotá los tipos de las funciones públicas. Si se usa FastAPI con E/S asíncrona, elegí clientes compatibles para evitar bloquear otras solicitudes.
- Para operaciones restringidas, obtené la identidad de la sesión validada y comprobá el permiso sobre el recurso. Por ejemplo, si una tarea permite editar el perfil propio, verificá también qué ocurre al intentar editar el de otro cuidador. La elección del proveedor de autenticación sigue en los [acuerdos del proyecto](../harness/memory/proyecto.md).

## Persistencia y pruebas

Antes del primer cambio de esquema, consultá qué servicio controla las migraciones y con qué herramienta. Si sigue abierto y la tarea depende de eso, aplicá `grill-with-docs`. Una vez elegida, conservá un único historial de migraciones. Revisá el cambio generado y probalo sobre una base aislada con datos representativos de la versión anterior cuando existan.

Para una regla de dominio, verificá el resultado con entradas concretas y sin depender de la red. Para un endpoint, comprobá una solicitud válida y el rechazo relevante a través de HTTP. Si la garantía depende de una restricción o un permiso de PostgreSQL, comprobala con la base de pruebas y el rol correspondiente. Registrá qué caso pasó y qué quedó pendiente si el servicio todavía no se puede ejecutar.

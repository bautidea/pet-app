# Frontend de pet-app

Aplicá las [instrucciones de la raíz](../AGENTS.md) al trabajo dentro de `frontend/`. Antes de crear una pantalla, identificá quién la usa, qué decisión debe poder tomar y qué información necesita para hacerlo. Por ejemplo, en un perfil de cuidador debería poder distinguir las condiciones que declara el cuidador de las reseñas que escriben otros dueños. Los campos y acciones concretos se definen en la tarea.

## Pantallas y estado

Consultá la fila **Frontend** de la [distribución por agente](../harness/skills-por-agente.md#perfiles-y-skills-de-especialidad). Para crear una pantalla aplicá `frontend-design`. Al editar TSX, aplicá `typescript-best-practices`. Para comprobar el recorrido local en el navegador, usá `webapp-testing`. Cada etapa incorpora las skills compartidas que le correspondan.

- Para diseñar una interacción, usá el selector con el rol UX. Al pasar a código, aplicá las entradas de frontend correspondientes a los archivos y componentes que realmente toques. Si se adopta shadcn/ui, revisá primero los componentes configurados en el proyecto.
- Mantené junto al componente el estado de una interacción simple, como una sección expandida. Si se elige el stack propuesto, React Hook Form administrará la edición y validación del formulario, TanStack Query la lectura y actualización de datos del servidor, y Zustand el estado propio del cliente que requiera coordinación compleja. Evitá mantener dos copias editables del mismo perfil.
- Si se adopta TypeScript, modelá los estados que la pantalla puede mostrar y validá los datos externos al recibirlos. Usá las capacidades del navegador y los componentes existentes antes de agregar paquetes.

## Integración y verificación

Cuando la pantalla consuma una API, revisá con [backend](../backend/AGENTS.md) los campos, los permisos y los errores esperados. Reutilizá el cliente HTTP del proyecto si existe y mantené la configuración pública de conexión fuera de los componentes. Las credenciales privadas pertenecen al servidor.

Comprobá el resultado visible con datos ficticios en un navegador local. Para una lista remota, distinguí la carga, los resultados, la lista vacía y un fallo de red. Para una interacción, comprobá que se pueda completar con teclado y en una pantalla angosta. Ejecutá las comprobaciones de tipos, pruebas o lint disponibles que cubran el cambio. Si el entregable es sólo un diseño, indicá qué comportamiento requerirá verificación al implementarlo.

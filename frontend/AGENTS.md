# Frontend de pet-app

Aplicá las [instrucciones de la raíz](../AGENTS.md) al trabajo dentro de `frontend/`. Antes de crear una pantalla, identificá quién la usa, qué decisión debe poder tomar y qué información necesita para hacerlo. Por ejemplo, en un perfil de cuidador debería poder distinguir las condiciones que declara el cuidador de las reseñas que escriben otros dueños. Los campos y acciones concretos se definen en la tarea.

## Pantallas y estado

Consultá las [skills por tarea](../../general-harness/skills-por-tarea.md) al pasar del diseño a la implementación y a la verificación. Combiná las condiciones de interfaz, lenguaje e integración que correspondan al cambio. Por ejemplo, corregir un tipo en un archivo TSX requiere revisar TypeScript aunque el aspecto de la pantalla siga igual.

- Al trabajar con shadcn/ui, revisá primero los componentes configurados en el proyecto.
- Mantené junto al componente el estado de una interacción simple, como una sección expandida. Usá React Hook Form para editar y validar formularios y TanStack Query para leer y actualizar datos del servidor. Reservá Zustand para estado exclusivo del cliente cuando la interacción sea compleja o el caso quede fuera del alcance de TanStack Query. Evitá mantener dos copias editables del mismo perfil.
- En TypeScript, modelá los estados que la pantalla puede mostrar y validá los datos externos al recibirlos. Usá las capacidades del navegador y los componentes existentes antes de agregar paquetes.

## Integración y verificación

Cuando la pantalla consuma una API, seguí la [guía de backend](../backend/AGENTS.md#api-y-reglas-de-negocio) y contrastá los campos, permisos y errores esperados con el contrato HTTP. Reutilizá el cliente HTTP del proyecto si existe y mantené la configuración pública de conexión fuera de los componentes. Las credenciales privadas pertenecen al servidor.

Comprobá el resultado visible con datos ficticios en un navegador local. Para una lista remota, distinguí la carga, los resultados, la lista vacía y un fallo de red. Para una interacción, comprobá que se pueda completar con teclado y en una pantalla angosta. Ejecutá las comprobaciones de tipos, pruebas o lint disponibles que cubran el cambio. Si el entregable es sólo un diseño, indicá qué comportamiento requerirá verificación al implementarlo.

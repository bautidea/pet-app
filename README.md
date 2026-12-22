# pet-app

pet-app es un proyecto web para conectar a dueños de mascotas con cuidadores. El [piloto](docs/plan-de-trabajo.md#modelo-de-servicio) comenzará con paseos de perros en Bahía Blanca. El objetivo es que el dueño pueda comparar qué servicio ofrece cada cuidador, en qué condiciones y qué experiencias comparten otros usuarios.

**Estado actual.** El repositorio contiene el plan de trabajo y la integración con el harness compartido. El frontend y el backend están en etapa de diseño.

## Contexto inicial

El [plan de trabajo](docs/plan-de-trabajo.md#primera-entrega-técnica) propone empezar con dos perfiles ficticios de paseadores. Si un dueño necesita un paseo para un perro grande y solo uno de los paseadores lo admite, ¿puede identificarlo desde el celular y explicar qué dato le permitió elegir?

La primera entrega técnica propone seguir esa condición desde la base de datos hasta la pantalla. La prueba consiste en cambiarla en la base y recargar el perfil. El dueño debería ver el dato actualizado, incluso después de reiniciar el servidor.

## Estructura del proyecto

| Directorio | Para qué consultarlo |
| --- | --- |
| [frontend/](frontend/README.md) | Entender cómo se presentarían el listado, el detalle del perfil y las reseñas. |
| [backend/](backend/README.md) | Revisar qué información puede devolver el servidor y cómo comprobar que los cambios se conservan. |
| [docs/](docs/plan-de-trabajo.md) | Consultar la secuencia propuesta de entregas, los criterios de aceptación y las decisiones pendientes. |
| [harness/](harness/README.md) | Iniciar una tarea desde el [AGENTS.md raíz](AGENTS.md) o retomar el trabajo de una sesión anterior. |

## Stack tecnológico previsto

Los [lineamientos originales](harness/contexto-inicial-me.md) describen el punto de partida. El desarrollo empieza por la web y contempla una aplicación web progresiva (PWA). Cada herramienta se incorporará cuando la funcionalidad en desarrollo la necesite.

| Área | Tecnología y uso previsto |
| --- | --- |
| Frontend | Vite, React y TypeScript para desarrollar la interfaz web. |
| Formularios | React Hook Form para gestionar los campos y sus validaciones. |
| Datos del servidor | TanStack Query para consultar y actualizar los datos que devuelve la API. |
| Estado del cliente | Zustand solo para estado que vive en el frontend, cuando una interacción compleja requiere gestionarlo o el caso queda fuera del alcance de TanStack Query. |
| Componentes y estilos | shadcn/ui con Tailwind CSS. |
| Backend | Python con FastAPI para la API y las reglas de negocio. |
| Base de datos | Supabase Postgres mediante [conexión directa o Session Pooler según la red](docs/plan-de-trabajo.md#persistencia-del-mvp). |
| Acceso a datos y migraciones | SQLAlchemy 2.0 con Psycopg 3 para consultas asíncronas y pool de conexiones. Alembic para migraciones. |
| Autenticación | Supabase Auth o Better Auth. La elección del proveedor sigue abierta. |
| PWA | Workbox para la implementación y Chrome Lighthouse para las auditorías. |
| Contenedores | Docker. |
| Alojamiento | Railway para frontend y backend. Queda por definir cómo desplegar ambos servicios. |

Los [acuerdos del proyecto](harness/memory/proyecto.md#stack-de-referencia) registran las decisiones posteriores sobre el stack.

## Skills del proyecto

El [catálogo de 21 skills](docs/skills-del-proyecto.md) explica qué aporta cada una en tareas de documentación, diseño, desarrollo y pruebas.
Para trabajar con el harness ubicá `general-harness/` junto a `pet-app/`. La [tabla compartida](../general-harness/skills-por-tarea.md) define la selección y las exclusiones. Los enlaces al central se resuelven en disco.

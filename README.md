# pet-app

La [guía de desarrollo](harness/README.md) explica cómo iniciar una tarea, verificar el resultado y retomarla en otra sesión. Los [acuerdos vigentes](harness/memory/proyecto.md) distinguen el objetivo del producto de las tecnologías en evaluación.

## Contexto inicial

[

    Vamos a crear una aplicación para el cuidado de mascotas.

    El objetivo de la aplicación es el cuidado temporal de las mascotas. La aplicación linkea cuidadores con dueños de mascota.
    Los dueños ingresan en la aplicacion cuando tienen que salir de sus casas y no tienen quien les cuide el perro (Puede ser por unas horas o por algun viaje programado). En la aplicacion hay perfiles de cuidadores (debidamente informados, con informacion necesaria para constatar el servicio que ofrecen, en que condiciones, y que calidad de persona tienen, asi como reviews de usuarios) que ofrecen sus servicios.

    La aplicacion sera desarrollada en primera instancia como web, se plantea una PWA (Progressive Web App), planeo utilizar el siguiente stack (aunque no es el definitivo):
    - Frontend:  Vite + React+ TypeScript + React Hook Form + TanStack Query + Zustand (Cuando el estado tenemos que gestionalo nosotros, ya sea, por que se diseña una interaccion compleja o cuando el caso no es abarcado por TanStack Query. Se utiliza solamente para el estado que vive en el front end).
    - Frontend componentes: shadcn/ui con Tailwind CSS
    - Backend: Python + FastAPI
    - Database: Supabase Postgres
    - Hosting: Railway (backend service + frontend service, todavia se esta planeando el deploy mas optimo).
    - Auth: Supabase Auth o Better Auth (a evaluar).
    - PWA Auth & Audit: ChromeLighthouse.
    - PWA Implementation: Workbox
    - Contenerizacion: Docker.
    - ORM: Drizzle ORM.
    - DB Migrations: Drizzle kit.

    El stack lo validadremos luego para ver si resulta lo mas optimo.

### Estructura inicial del proyecto

El [AGENTS.md de la raíz](AGENTS.md) es el punto de entrada para los agentes. Al recibir un pedido, el agente consulta las reglas comunes y la guía del área donde va a trabajar. Cada directorio tiene su propio `AGENTS.md` con instrucciones específicas. Los archivos con `DRAFT` en el nombre se conservan como referencia.

| Directorio                      | Qué contiene o se desarrollará allí                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [frontend/](frontend/AGENTS.md) | La interfaz web que usarán dueños y cuidadores. Por ejemplo, cuando un dueño abra un perfil, el frontend mostrará las condiciones del servicio y las reseñas.                                                                                                                                                                                                                                 |
| [backend/](backend/AGENTS.md)   | La lógica del servidor y el acceso a los datos. En el ejemplo del perfil, el backend recibirá la consulta del frontend, recuperará la información que el dueño puede ver y la devolverá para mostrarla en pantalla.                                                                                                                                                                           |
| [docs/](docs/AGENTS.md)         | Las especificaciones del producto y las decisiones técnicas que consulta el equipo. Aquí se puede definir, por ejemplo, qué información debe mostrar el perfil y cómo comprobar que cumple lo acordado.                                                                                                                                                                                       |
| [harness/](harness/README.md)   | Las instrucciones que organizan el trabajo de los agentes. `.skills/` reúne las skills locales y [skills-por-agente.md](harness/skills-por-agente.md) indica cuáles corresponden a cada rol. [memory/proyecto.md](harness/memory/proyecto.md) conserva los acuerdos vigentes y [context-session/actual.md](harness/context-session/actual.md) registra el avance para retomar en otra sesión. |

Por ahora, `frontend/` y `backend/` contienen las guías de trabajo y sus borradores. El código y las dependencias se incorporarán con cada funcionalidad.

    Mi experiencia en el desarrollo full-stack es poca, iniciado, por lo que se te exige explicar con claridad, relacionando conceptos y funcionalidades. Cuento con experiencia en desarrollo pero mas para la parte de Machine Learning.

    El desarrollo de la aplicacion sera progresivo, sin pegar grandes saltos complejos de seguir, por lo tanto el stack se ira instalando a medida que se necesite, no se debe validar que este todo instalado desde el inicio, sino que a medida que vamos necesitando algo lo vamos agregando.

]

## Skills del proyecto

El catálogo que sigue reúne las 20 skills seleccionadas. El [selector por rol y tarea](harness/.skills/using-superpowers/SKILL.md) define su activación automática. El inventario completo, las condiciones de uso y las candidatas de frontend y backend están en [la auditoría de skills](harness/auditoria-skills.md).

| Área           | Skill                                 | Cuándo se usa y qué aporta                                                                                                                                                                          |
| -------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Contexto       | `grill-with-docs`                     | Consultar primero la documentación. Si queda una decisión que cambia la implementación, preguntar al usuario por ella y registrar el acuerdo cuando corresponda.                                    |
| Conversación   | `i-have-adhd`                         | En cada respuesta, presentar primero lo que importa, explicar los términos necesarios y ordenar los pasos que el usuario tenga que seguir.                                                          |
| Conversación   | `humanizer`                           | En cada respuesta, conservar los hechos y adaptar el tono al español y al estilo de explicación observado en la conversación. Se combina con la anterior.                                           |
| Documentación  | `writing-for-agents`                  | Al escribir cualquier archivo de consumo exclusivo del harness, sea Markdown, JSON u otro formato. Definir condiciones, acciones y resultado verificable respetando el esquema del lector.          |
| Código         | `ponytail`                            | Antes de escribir o modificar cualquier código, incluidas pruebas, SQL y scripts. Reutilizar lo existente, resolver el caso completo y verificar el comportamiento.                                 |
| Coordinación   | `using-superpowers`                   | Al iniciar una tarea o cambiar su alcance, seleccionar las skills locales aplicables y combinar las transversales con las de la especialidad.                                                       |
| UX             | `ui-ux-pro-max`                       | Al diseñar o revisar una pantalla, consultar el catálogo local para fundamentar decisiones de interacción, accesibilidad, tipografía, color y adaptación móvil.                                     |
| UX             | `principle-experience-first`          | Cuando hay alternativas de producto, comparar su efecto en la tarea principal del usuario y priorizar la que reduzca fricción.                                                                      |
| Frontend       | `frontend-design`                     | En cada componente nuevo o rediseñado, definir jerarquía, paleta, tipografía y distribución antes de implementar. Revisar contraste, interacción y coherencia con la identidad del producto.        |
| Frontend       | `web-design-guidelines`               | Al revisar una interfaz, contrastar la implementación con la guía local de accesibilidad e interacción y señalar hallazgos por archivo y línea.                                                     |
| Frontend       | `vercel-react-best-practices`         | Al implementar o revisar React, detectar solicitudes en cascada, dependencias pesadas y renderizados evitables. En Vite, aplicar las reglas compatibles con el cliente.                             |
| Frontend       | `typescript-best-practices`           | Al leer o modificar TypeScript, representar estados válidos, validar datos externos y mantener contratos explícitos entre componentes y API.                                                        |
| Backend        | `supabase-postgres-best-practices`    | En cambios de esquema, migraciones o consultas, revisar ocho áreas de PostgreSQL: consultas, conexiones, seguridad y RLS, esquema, concurrencia, acceso a datos, diagnóstico y funciones avanzadas. |
| Backend        | `create-auth`                         | Si se elige Better Auth, preparar la primera integración en un entorno JS/TS compatible, con adaptador, rutas, cliente y verificación de sesión.                                                    |
| Backend        | `better-auth-best-practices`          | Si se adopta Better Auth, mantener configuración, sesiones, adaptadores y plugins de acuerdo con la versión utilizada.                                                                              |
| Backend        | `better-auth-security-best-practices` | Si se adopta Better Auth, revisar orígenes permitidos, CSRF, cookies, secretos y límites de frecuencia al cambiar el acceso a la aplicación.                                                        |
| Testing        | `webapp-testing`                      | Probar en un navegador local un flujo completo y sus errores con Playwright. Usar datos de prueba y conservar solo la evidencia necesaria.                                                          |
| Contratos HTTP | `api-design-principles`               | Backend define rutas, filtros, paginación, errores y formatos compartidos. Frontend y QA la usan al revisar ese contrato.                                                                           |
| Frontend       | `shadcn`                              | Al crear, ajustar o diagnosticar componentes shadcn/ui. Consultar primero configuración, tipos y componentes locales.                                                                               |
| Testing        | `python-testing-patterns`             | Backend y QA la usan para diseñar pruebas de dominio, endpoints y persistencia con pytest y datos aislados.                                                                                         |

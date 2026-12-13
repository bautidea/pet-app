# Skills del proyecto

Estas 21 skills cubren las tareas principales de pet-app. La [tabla de tareas](../../general-harness/skills-por-tarea.md) reúne las condiciones de activación de todos los paquetes compartidos. La [auditoría](../../general-harness/auditoria-skills.md) documenta su evaluación.

| Grupo | Skills |
| --- | --- |
| [Contexto y documentación](#contexto-y-documentación) | 6 |
| [Diseño e interfaz](#diseño-e-interfaz) | 7 |
| [API, datos y autenticación](#api-datos-y-autenticación) | 5 |
| [Código y pruebas](#código-y-pruebas) | 3 |

## Contexto y documentación

| Skill | Qué aporta |
| --- | --- |
| [`using-superpowers`](../../general-harness/.skills/using-superpowers/SKILL.md) | Al iniciar un pedido o cambiar de operación, combinar las skills aplicables a la tarea y a la tecnología utilizada. |
| [`grill-with-docs`](../../general-harness/.skills/grill-with-docs/SKILL.md) | Consultar primero la documentación. Si queda una decisión que cambia la implementación, preguntar al usuario por ella y registrar el acuerdo cuando corresponda. |
| [`i-have-adhd`](../../general-harness/.skills/i-have-adhd/SKILL.md) | En cada respuesta, presentar primero lo que importa, explicar los términos necesarios y ordenar los pasos que el usuario tenga que seguir. |
| [`humanizer`](../../general-harness/.skills/humanizer/SKILL.md) | En cada respuesta, conservar los hechos y adaptar el tono al español y al estilo de explicación observado en la conversación. Se combina con la anterior. |
| [`writing-for-agents`](../../general-harness/.skills/writing-for-agents/SKILL.md) | Al escribir cualquier archivo de consumo exclusivo del harness, sea Markdown, JSON u otro formato. Definir condiciones, acciones y resultado verificable respetando el esquema del lector. |
| [`github-readme-generator`](../../general-harness/.skills/github-readme-generator/SKILL.md) | Crear o actualizar README a partir de archivos y ejemplos verificables del proyecto. Una auditoría identifica problemas y propone correcciones. |

## Diseño e interfaz

| Skill | Qué aporta |
| --- | --- |
| [`principle-experience-first`](../../general-harness/.skills/principle-experience-first/SKILL.md) | Cuando hay alternativas de producto, comparar su efecto en la tarea principal del usuario y priorizar la que reduzca fricción. |
| [`ui-ux-pro-max`](../../general-harness/.skills/ui-ux-pro-max/SKILL.md) | Al diseñar o revisar una pantalla, consultar el catálogo local para fundamentar decisiones de interacción, accesibilidad, tipografía, color y adaptación móvil. |
| [`frontend-design`](../../general-harness/.skills/frontend-design/SKILL.md) | En cada componente nuevo o rediseñado, definir jerarquía, paleta, tipografía y distribución antes de implementar. Revisar contraste, interacción y coherencia con la identidad del producto. |
| [`shadcn`](../../general-harness/.skills/shadcn/SKILL.md) | Al crear, ajustar o diagnosticar componentes shadcn/ui. Consultar primero configuración, tipos y componentes locales. |
| [`web-design-guidelines`](../../general-harness/.skills/web-design-guidelines/SKILL.md) | Al revisar una interfaz, contrastar la implementación con la guía local de accesibilidad e interacción y señalar hallazgos por archivo y línea. |
| [`vercel-react-best-practices`](../../general-harness/.skills/vercel-react-best-practices/SKILL.md) | Al implementar o revisar React, detectar solicitudes en cascada, dependencias pesadas y renderizados evitables. En Vite, aplicar las reglas compatibles con el cliente. |
| [`typescript-best-practices`](../../general-harness/.skills/typescript-best-practices/SKILL.md) | Al leer o modificar TypeScript, representar estados válidos, validar datos externos y mantener contratos explícitos entre componentes y API. |

## API, datos y autenticación

| Skill | Qué aporta |
| --- | --- |
| [`api-design-principles`](../../general-harness/.skills/api-design-principles/SKILL.md) | Definir rutas, filtros, paginación, errores y formatos compartidos. Verificar que el cliente pueda consumir la respuesta. |
| [`supabase-postgres-best-practices`](../../general-harness/.skills/supabase-postgres-best-practices/SKILL.md) | En cambios de esquema, migraciones o consultas, revisar ocho áreas de PostgreSQL: consultas, conexiones, seguridad y RLS, esquema, concurrencia, acceso a datos, diagnóstico y funciones avanzadas. |
| [`create-auth`](../../general-harness/.skills/create-auth/SKILL.md) | Si se elige Better Auth, preparar la primera integración en un entorno JS/TS compatible, con adaptador, rutas, cliente y verificación de sesión. |
| [`better-auth-best-practices`](../../general-harness/.skills/better-auth-best-practices/SKILL.md) | Si se adopta Better Auth, mantener configuración, sesiones, adaptadores y plugins de acuerdo con la versión utilizada. |
| [`better-auth-security-best-practices`](../../general-harness/.skills/better-auth-security-best-practices/SKILL.md) | Si se adopta Better Auth, revisar orígenes permitidos, CSRF, cookies, secretos y límites de frecuencia al cambiar el acceso a la aplicación. |

## Código y pruebas

| Skill | Qué aporta |
| --- | --- |
| [`ponytail`](../../general-harness/.skills/ponytail/SKILL.md) | Antes de escribir o modificar cualquier código, incluidas pruebas, SQL y scripts. Reutilizar lo existente, resolver el caso completo y verificar el comportamiento. |
| [`webapp-testing`](../../general-harness/.skills/webapp-testing/SKILL.md) | Probar en un navegador local un flujo completo y sus errores con Playwright. Usar datos de prueba y conservar solo la evidencia necesaria. |
| [`python-testing-patterns`](../../general-harness/.skills/python-testing-patterns/SKILL.md) | Diseñar pruebas de dominio, endpoints y persistencia con pytest y datos aislados. |

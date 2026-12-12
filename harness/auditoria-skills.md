# Auditoría de las skills de pet-app

La revisión del 3 de diciembre de 2026 abarcó 34 paquetes y 385 archivos. Los 34 puntos de entrada tenían YAML legible, nombre único coincidente con la carpeta y descripción. Las tablas de selección recogen esa evaluación original. El [catálogo del proyecto](../docs/skills-del-proyecto.md) explica el aporte de las skills principales y el [selector](.skills/using-superpowers/SKILL.md) consulta las [condiciones vigentes por tarea](skills-por-tarea.md).

## Incorporación del 12 de diciembre de 2026

[github-readme-generator](.skills/github-readme-generator/SKILL.md) incorpora la creación, actualización y auditoría de README. El paquete contiene instrucciones en Markdown, cuatro referencias y su licencia. Las guías piden justificar comandos y ejemplos con archivos del proyecto, proteger los datos privados y revisar los enlaces. Las plantillas de insignias usan direcciones de ejemplo que requieren evidencia del repositorio antes de publicarse.

En pet-app, cada README de área describe su propio alcance. Las instrucciones para ejecutar un servicio se agregan cuando existe una forma comprobable de iniciarlo. Una consulta que sólo usa el README como fuente sigue las reglas de la tarea solicitada.

## Selección principal

| Skill | Evaluación para pet-app |
| --- | --- |
| grill-with-docs | Lista para consultar el proyecto y plantear una decisión pendiente. Se quitó la dependencia de una herramienta denominada Skill. Las dos guías complementarias existen localmente. |
| i-have-adhd | Aplicar en cada respuesta junto con humanizer. La entrada local prioriza claridad, evita asumir un diagnóstico y permite terminar una respuesta sin imponerle una tarea al usuario. |
| humanizer | Aplicar a la conversación. Usar ejemplos que el usuario ya dio y preservar el contenido técnico. El paquete incluye archivos de mantenimiento y plugins de otros entornos que no son puntos de entrada. |
| writing-for-agents | Aplicar a archivos de uso exclusivo del harness, incluso si son datos estructurados. Validar por separado el esquema del consumidor. |
| ponytail | Aplicar antes de cualquier cambio de código. La sencillez incluye validar el cambio y mantener controles de acceso y manejo de errores. |
| using-superpowers | Selector local de skills disponibles. Se reemplazaron las llamadas obligatorias a brainstorming y systematic-debugging, ausentes del directorio. |
| ui-ux-pro-max | Consultar el catálogo local al diseñar pantallas. Se tradujeron al inglés las instrucciones en chino y se corrigió la ruta del buscador. Se probó una copia aislada con solo ui-ux-pro-max: tanto la búsqueda de foco de teclado como la generación de un sistema de diseño para reservas devolvieron resultados. Los archivos design y banner-design no fueron necesarios. La opción de persistir un diseño escribe archivos y es una operación distinta. |
| principle-experience-first | Aplicar en decisiones de alcance o UX. Por ejemplo, evaluar qué información necesita el dueño para confiar en un cuidador antes de iniciar una reserva. |
| frontend-design | Aplicar en cada componente nuevo o rediseñado. Compatible con React y Vite. |
| web-design-guidelines | Usar para revisión. Se verificó el SHA-256 de references/command.md contra el declarado en la entrada. La revisión ordinaria es local. |
| vercel-react-best-practices | Usar en React para carga de datos, tamaño del paquete y renderizado. Las reglas de Next.js, servidores React y caché de servidor requieren esa arquitectura. |
| typescript-best-practices | Usar en archivos TS/TSX. La entrada ahora explica las reglas por sí misma y conserva sus ejemplos locales. |
| supabase-postgres-best-practices | Usar con PostgreSQL, independientemente de la elección de autenticación. Su valor para reservas incluye restricciones, transacciones, índices y aislamiento por usuario. Una guía de SQL no decide quién ejecuta las migraciones. |
| create-auth | Condicional a elegir Better Auth y definir dónde se ejecutará su servidor JS/TS. Activar una vez al crear la integración. |
| better-auth-best-practices | Condicional al mismo proveedor. Consultar en cambios de sesiones, adaptadores o plugins. Revisar versión y destino antes de usar los ejemplos de generación o migración. |
| better-auth-security-best-practices | Condicional al mismo proveedor. Revisar controles del proveedor. Las reglas de acceso de negocio a perfiles y reservas necesitan además pruebas propias. |
| webapp-testing | Playwright para recorridos de navegador contra una app local. El helper acepta comandos de shell y los ejemplos capturan consola o pantallas. Usar servidor conocido, cuentas de prueba y evidencias redactadas. |
| api-design-principles | Contratos REST compartidos. La plantilla de FastAPI usa datos de ejemplo, hosts abiertos y operaciones sin autorización. Usarla como referencia de formato. |
| python-testing-patterns | Pruebas con pytest para verificar el backend. Aislar fixtures y conexiones antes de preparar o limpiar datos. |
| shadcn | Componentes y configuración de shadcn/ui. Se retiraron la invocación de shell al cargar y la preautorización de la CLI. |

## Las otras 14 skills

| Skill | Propósito | Uso recomendado |
| --- | --- | --- |
| grilling | Entrevistar por rondas sobre decisiones relacionadas. | Auxiliar cuando grill-with-docs requiere una entrevista amplia. |
| domain-modeling | Definir vocabulario del dominio, glosario y decisiones de arquitectura. | Auxiliar cuando se acuerdan conceptos como solicitud, disponibilidad o reserva. |
| vercel-composition-patterns | Diseñar APIs de componentes y separar estado, composición y presentación. | Incorporar al frontend cuando un componente acumule variantes o demasiadas propiedades. Verificar la versión de React antes de aplicar ejemplos. |
| ui-styling | Implementar controles con shadcn/ui y Tailwind. | Útil si se confirma el stack. La guía se puede consultar por separado del instalador, que permite agregar todos los componentes y sobrescribir archivos. |
| design-system | Estructurar tokens y especificar componentes. | Consultar cuando varias pantallas compartan decisiones de diseño. Los generadores escriben archivos y el paquete también contiene material para presentaciones. |
| ponytail-review | Revisar el cambio concreto y sus casos límite. | A demanda, antes de dar por terminado un cambio. |
| ponytail-audit | Revisar el proyecto completo por defectos y priorizar hallazgos. | A demanda, con alcance definido y evidencia mínima. |
| ponytail-debt | Reunir de los comentarios los atajos técnicos pendientes. | A demanda, cuando haya código con esas anotaciones. |
| ponytail-gain | Presentar el benchmark publicado de Ponytail. | Fuera del flujo de desarrollo. El informe original citado no está incluido y sus cifras no miden pet-app. |
| ponytail-help | Mostrar ayuda del plugin de origen. | Solo referencia. Las funciones de importar sesiones, actualizar plugins o modificar configuración global quedan fuera del harness. |
| brand | Aplicar reglas de marca y sincronizar activos y tokens. | Reservar hasta tener identidad de marca y archivos de destino definidos. El sincronizador escribe en más de un archivo. |
| banner-design | Generar variantes de banners mediante un flujo de dirección de arte. | Inactiva. Remite a ai-artist y ai-multimodal y a rutas de Claude ausentes. |
| design | Coordinar identidad, logos e iconos y su generación con IA. | Inactiva. Los generadores buscan archivos de entorno y usan Gemini. |
| slides | Crear presentaciones HTML con guías de narrativa, gráficos y estilos. | Fuera del desarrollo inicial. Activar solo para un encargo de presentaciones. |

## Seguridad, idioma e invocación

- Se leyeron los archivos como UTF-8 y se buscaron indicios de claves AWS, GitHub, Google y OpenAI, JWT, claves privadas y asignaciones literales de secretos. La búsqueda no produjo coincidencias con esos patrones. Se revisaron puntos de acceso a entorno, llamadas externas, subprocesos y escrituras relevantes. Los 40 archivos Python del inventario inicial se analizaron sin importarlos. La revisión estática no permite certificar el comportamiento de servicios remotos, dependencias futuras o comandos con entradas arbitrarias.
- En design/scripts/icon/generate.py y los generadores de logo e identidad corporativa, la preparación de credenciales lee archivos de entorno y la generación usa un proveedor externo. El riesgo es usar credenciales ajenas al proyecto y enviar contenido de la tarea. No se observó una transferencia durante la auditoría. Mantener el paquete fuera de la selección automática.
- En webapp-testing/scripts/with_server.py, el parámetro del servidor pasa a un shell. El ejemplo examples/console_logging.py imprime y guarda el texto de consola sin filtrarlo. Para pet-app, comenzar con un servidor de pruebas ya iniciado. Evitar pasar entradas de usuarios al helper o guardar cookies, tokens o datos de dueños en evidencias.
- Las instrucciones operativas están en inglés. Se conservaron nombres propios, identificadores y el alias chino de Bauhaus en styles.csv como dato de búsqueda. Las respuestas y la documentación para el equipo están en español.
- El ejecutor lee `harness/.skills/<nombre>/SKILL.md` para cada coincidencia y resuelve las referencias desde el paquete. La lectura de instrucciones es independiente de la ejecución de herramientas. Para estas últimas, verificar el ejecutable, los argumentos, el directorio de trabajo, el acceso a red y los archivos de salida.
- Para verificar cambios en la selección, seguir los [criterios de mantenimiento](AGENTS.md) y comprobar los casos de conversación, escritura de instrucciones y desarrollo de interfaz. Incluir una evaluación de proveedores de autenticación para comprobar que las skills de integración requieren una elección previa.

Referencia del formato de los paquetes: [Agent Skills Specification](https://agentskills.io/specification).

## Qué incorporar para desarrollar desde cero

Instalaciones acumuladas aproximadas que mostraba skills.sh en la consulta. Miden adopción en ese catálogo. Una cifra alta por sí sola no acredita compatibilidad, seguridad ni uso real en producción.

| Ámbito | Skill y adopción | Decisión para el proyecto |
| --- | --- | --- |
| Diseño y React | [frontend-design](https://skills.sh/anthropics/skills/frontend-design), 1,2 M; [vercel-react-best-practices](https://skills.sh/vercel-labs/agent-skills/vercel-react-best-practices), 956,8 mil en el [ranking](https://skills.sh/) | Conservar las copias locales. Cubren diseño y rendimiento. |
| Componentes | [shadcn](https://skills.sh/shadcn-ui/ui/shadcn), 169,8 mil | Incorporada. La copia local lee el proyecto sin disparar la CLI al cargarse. |
| Desarrollo frontend | [frontend-patterns](https://skills.sh/affaan-m/ecc/frontend-patterns), 8,8 mil | Candidata para formularios, estado y patrones de React. Aprovechar primero composición y estilo locales. En el primer flujo conectado, definir quién controla los datos remotos, los formularios y el estado puramente visual. |
| Contrato HTTP | [api-design-principles](https://skills.sh/wshobson/agents/api-design-principles), 32,5 mil | Incorporada. Acordar recursos, paginación, validación y errores entre Vite y FastAPI. Seleccionar la parte REST. |
| Implementación backend | [fastapi-templates](https://skills.sh/wshobson/agents/fastapi-templates), 27,3 mil | Si se confirma FastAPI, usar routers, esquemas y dependencias para el primer caso de uso. Adoptar capas cuando resuelvan un problema concreto. Evitar duplicar autenticación con la de la plantilla. |
| Testing backend | [python-testing-patterns](https://skills.sh/wshobson/agents/python-testing-patterns), 42,4 mil | Incorporada. Cubrir reglas de negocio con pytest y probar permisos, transacciones y concurrencia con una base PostgreSQL de prueba. Playwright cubre el recorrido visible. |

**Primera funcionalidad sugerida.** Buscar cuidadores disponibles por fecha. React envía los filtros y representa carga, resultados, vacío y error. La API valida el rango y devuelve resultados paginados con un contrato estable. PostgreSQL filtra la disponibilidad. Una prueba de API verifica el contrato y una de navegador verifica qué ve el dueño. Este recorrido permite comprobar qué guía falta antes de ampliar el catálogo.

**Decisiones pendientes.** El README propone FastAPI y herramientas TypeScript para el acceso a datos y las migraciones. Definir qué servicio controla el esquema antes de adoptar plantillas. Elegir por separado Supabase Auth o Better Auth. Más adelante, la reserva concurrente, el funcionamiento sin conexión de la PWA y la observabilidad requieren criterios del proyecto; la selección actual no los cubre de extremo a extremo.

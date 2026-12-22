# Plan de trabajo de pet-app

**Plan aprobado el 12 de diciembre de 2026.** Vamos a desarrollar una funcionalidad por vez, desde la decisión del usuario hasta la prueba de que funciona de punta a punta. La primera será comparar dos perfiles de cuidadores. Empezamos por definir el caso y bocetar la experiencia. Después conectamos esas mismas vistas en React con FastAPI y Postgres.

El [piloto](#modelo-de-servicio) comienza con paseos de perros en Bahía Blanca. La primera entrega permitirá comparar dos paseadores. En la etapa 8 incorporaremos las solicitudes y respuestas dentro de la web. Los [acuerdos del proyecto](../harness/memory/proyecto.md) registran los cambios aprobados sobre el stack original.

## 1. Cómo desarrollan aplicaciones los profesionales

Tomamos como referencia principal el capítulo 11 de *Shape Up*. Adaptamos la experiencia de Basecamp a un proyecto individual en el que también se aprende desarrollo web. Cada entrega permite probar una interacción concreta y entender cómo se conectan las tecnologías que la hacen posible.

| Fuente | Aplicación en pet-app |
| --- | --- |
| [Teresa Torres, entrevistas sobre experiencias concretas](https://www.producttalk.org/story-based-customer-interviews/) | Reconstruir cómo resolvieron el último cuidado. Para evaluar el boceto, observar qué hacen con él. |
| [Ryan Singer, capítulo 11 de Shape Up, Basecamp](https://basecamp.com/shapeup/3.2-chapter-11) | Integrar pronto una interacción central. En este caso, abrir un perfil antes de diseñar registro y paneles. |
| [Martin Fowler, pruebas y despliegue por etapas](https://www.martinfowler.com/bliki/DeploymentPipeline.html) | Ejecutar controles rápidos antes de las pruebas de integración y del despliegue. |
| [Paul Graham, experiencia inicial de Airbnb](https://www.paulgraham.com/ds.html) | En el piloto, ayudar personalmente a los primeros cuidadores a describir su oferta y registrar las dudas que se repiten. |
| [DORA, trabajo en lotes pequeños](https://dora.dev/capabilities/working-in-small-batches/) | Reducir el tiempo entre un cambio, su prueba y la decisión de conservarlo o corregirlo. |
| [Universidad de Helsinki, Full Stack Open](https://fullstackopen.com/es/part2/obteniendo_datos_del_servidor/) | Aprender a mostrar datos en React y después obtenerlos desde un servidor. Para este ejercicio usamos FastAPI. |

Los relatos de Basecamp y Airbnb son experiencias de equipos concretos. DORA aporta evidencia sobre el tamaño de los cambios y la rapidez para aprender de ellos. La modalidad y el orden exacto de pet-app se validan con sus participantes.

## 2. Frontend primero o backend primero

| Enfoque | Qué permite aprender pronto | Qué queda sin comprobar |
| --- | --- | --- |
| Completar primero el frontend | Si se entiende la navegación entre todas las pantallas. | Si los datos existen, qué puede ver cada cuenta y qué ocurre cuando el servidor rechaza una acción. |
| Diseñar primero la base y toda la API | Si las reglas conocidas se pueden representar y consultar. | Si un dueño encuentra la información que necesita para elegir. Cambiar la modalidad puede obligar a rehacer el esquema. |
| Completar una función por vez | Si una persona puede tomar una decisión con datos que atraviesan las capas de la aplicación. | El resto del producto sigue abierto. Cada entrega requiere una prueba concreta que indique dónde parar. |

Adoptamos la tercera opción, el **desarrollo por cortes verticales**. Las primeras seis etapas completan el primer corte. En cada funcionalidad siguiente empezamos por la duda que más cuesta resolver. Para comparar perfiles, empezamos por la interfaz. Si aceptar un pedido reserva el último cupo, conviene probar primero qué pasa cuando llegan dos aceptaciones simultáneas a la base.

### Cómo se amplía la aplicación

En un corte vertical seguimos una acción a través de las capas que necesita. El dueño envía su solicitud por la web y el paseador responde por el mismo canal. La publicación de una reseña dependerá de cómo se confirme que el cuidado ocurrió.

```mermaid
flowchart TD
    subgraph A["Consultar cuidadores"]
        A1["Abrir un perfil"] --> A2["Consultar datos públicos en FastAPI"] --> A3["Leer el perfil en Postgres"]
        A3 --> A4["Verificar las condiciones en el navegador"]
    end
    subgraph B["Solicitar cuidado"]
        B1["Enviar una solicitud"] --> B2["Validar el pedido en FastAPI"] --> B3["Guardar el pedido en Postgres"]
        B3 --> B4["Verificar el estado con ambas cuentas"]
    end
    subgraph C["Posible ampliación con reseñas"]
        C1["Escribir una reseña"] --> C2["Comprobar el permiso en FastAPI"] --> C3["Guardar la reseña en Postgres"]
        C3 --> C4["Verificar la reseña en el perfil"]
    end
    A4 --> B1
    B4 -.-> C1
```

## 3. Investigación y evaluación del stack

Los [lineamientos originales](../harness/contexto-inicial-me.md) definen el stack. La [plantilla oficial de FastAPI](https://github.com/fastapi/full-stack-fastapi-template) muestra una integración de React, TypeScript, Vite, Tailwind CSS, shadcn/ui, FastAPI, PostgreSQL y Docker. Sirve como referencia para consultar una integración puntual. Empezar con la plantilla completa incorporaría decisiones de autenticación y acceso a datos que siguen abiertas.

### Decisiones técnicas por entrega

| Tecnología | Evaluación | Cuándo y para qué incorporarla |
| --- | --- | --- |
| Vite | Mantener | Etapa 3. Ejecutar la web en desarrollo y generar la versión distribuible. |
| React | Mantener | Etapa 3. Construir el listado y el detalle con componentes. Seguir [Pensar en React](https://react.dev/learn/thinking-in-react). |
| TypeScript | Mantener | Etapa 3. Describir los datos de cada perfil y los estados de la interfaz. |
| Tailwind CSS | Mantener | Etapa 3. Aplicar el diseño inicial y adaptarlo a pantallas angostas. |
| [shadcn/ui](https://ui.shadcn.com/docs/installation/vite) | Mantener | Etapa 3. Incorporar los componentes que requieran las primeras vistas. |
| Python y FastAPI | Mantener | Etapa 4. Entregar los perfiles desde el servidor y aplicar las reglas de negocio. |
| [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/guides/does-this-replace-client-state) | Mantener | Etapa 4. Gestionar carga, errores y actualización de datos remotos. |
| [Supabase Postgres](https://supabase.com/docs/guides/database/connecting-to-postgres) | Mantener | Etapa 5. Conservar perfiles y consultarlos desde FastAPI. |
| SQLAlchemy 2.0 y Psycopg 3 | Aprobados para el MVP | Etapa 5. Consultar Supabase Postgres de forma asíncrona desde FastAPI. |
| Alembic | Aprobado para el MVP | Etapa 5. Mantener un único historial de migraciones. |
| [Docker](https://docs.railway.com/builds/dockerfiles) | Mantener | Etapa 6. Empaquetar los servicios para el primer despliegue. |
| [Railway](https://docs.railway.com/deployments/monorepo) | Mantener | Etapa 6. Evaluar dos servicios, uno por directorio, y separar la configuración pública de las credenciales privadas. |
| Supabase Auth o Better Auth | Elegir proveedor | Etapa 7. Identificar al usuario antes de permitir acciones privadas. |
| [React Hook Form](https://react-hook-form.com/get-started) | Mantener | Desde el primer formulario. Gestionar campos y errores al editar el perfil o enviar un pedido. |
| [Zustand](https://zustand.docs.pmnd.rs/learn/getting-started/introduction) | Condicionado a la necesidad | Si hay estado complejo exclusivo del cliente, como un borrador compartido entre vistas. Mantener las interacciones simples en React y los perfiles remotos en TanStack Query. |
| Workbox | Condicionado a la necesidad | Etapa 10. Evaluar el uso de un service worker para el funcionamiento sin conexión. |
| Lighthouse | Revisar alcance | Auditar rendimiento y accesibilidad desde que exista una web ejecutable. |

### Persistencia del MVP

El 18 de diciembre de 2026 se aprobó mantener el esquema, las consultas y las migraciones en Python. Drizzle ORM requiere TypeScript, lo que obligaría a coordinar el esquema con las consultas de FastAPI en otro lenguaje. Usaremos [SQLAlchemy 2.0](https://docs.sqlalchemy.org/en/20/dialects/postgresql.html) con Psycopg 3 para las consultas asíncronas y [Alembic](https://alembic.sqlalchemy.org/en/latest/) para versionar los cambios del esquema.

**Etapa 5.** FastAPI leerá `DATABASE_URL` en el servidor y usará una conexión cifrada con un rol de permisos mínimos. El navegador consultará la API. Para elegir la cadena de [conexión a Supabase](https://supabase.com/docs/guides/database/connecting-to-postgres), verificar la red del entorno.

| Entorno | Conexión |
| --- | --- |
| Desarrollo con IPv6 y backend persistente en Railway con IPv6 | Direct Connection, puerto 5432. |
| Red solo IPv4 sin acceso directo | Session Pooler de Supavisor, puerto 5432. Usar la cadena específica del pooler. |

SQLAlchemy reutilizará conexiones mediante un pool por proceso. Como punto de partida, evaluar `pool_size=5`, `max_overflow=5`, `pool_timeout=30` segundos y `pool_pre_ping=True`. Antes de fijar esos valores, multiplicar el máximo por proceso por la cantidad de procesos y réplicas. Reservar capacidad para migraciones y otras conexiones.

Para cerrar la etapa, crear el esquema desde una base de prueba vacía con Alembic, cargar los dos perfiles ficticios y leerlos desde la web. Comprobar que un cambio en la base se refleja en el perfil y que la API omite los campos privados.

**Etapa 6.** Habilitar [IPv6 saliente en Railway](https://docs.railway.com/networking/outbound-networking) para el servicio de FastAPI y verificar la conexión directa desde el contenedor desplegado.

### Autenticación

Evaluaría primero [Supabase Auth](https://supabase.com/docs/guides/auth). FastAPI puede [validar el token firmado de la sesión](https://supabase.com/docs/guides/auth/jwts) y comprobar el permiso sobre cada perfil. [Better Auth](https://better-auth.com/docs/installation) requiere decidir dónde ejecutar su parte de servidor en TypeScript y cómo comunicar la identidad a Python. La prueba debe cubrir inicio y cierre de sesión, edición del perfil propio y rechazo de una edición ajena.

### PWA y Lighthouse

Si se prioriza la instalación, probarla en un teléfono y revisar el manifiesto en [Chrome DevTools](https://developer.chrome.com/docs/devtools/progressive-web-apps). Si también se necesita una experiencia sin conexión, evaluar [Workbox](https://developer.chrome.com/docs/workbox) para gestionar la caché mediante un service worker. Probar que la web nunca muestre una solicitud como enviada sin confirmación del servidor. [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) sigue sirviendo para rendimiento y accesibilidad. [La versión 12 retiró la categoría PWA](https://github.com/GoogleChrome/lighthouse/releases/tag/v12.0.0).

## 4. Roadmap de desarrollo

### Las diez etapas

| Etapa | Resultado que permite avanzar |
| --- | --- |
| 1. Definición del producto y alcance del MVP | Acordamos qué problema resuelve la primera versión, para quién y hasta dónde llega el recorrido. |
| 2. Diseño y experiencia de usuario | El boceto permite comparar dos perfiles y justificar una elección desde el celular. |
| 3. Primer frontend | El listado y el detalle funcionan en React con datos ficticios locales. |
| 4. Primera API | La web consulta FastAPI y distingue una lista vacía de un error. |
| 5. Base de datos | Una condición modificada en Postgres se refleja en la web y se conserva al reiniciar el servicio. |
| 6. Primer despliegue | Desde otro dispositivo se puede repetir la consulta en el entorno de prueba. |
| 7. Usuarios y autenticación | Cada cuidador puede publicar y editar su perfil. El servidor rechaza cambios de terceros. |
| 8. Solicitudes de cuidado | El dueño selecciona las mascotas. La aceptación confirma el servicio y compromete los cupos correspondientes. Un rechazo no genera reserva. |
| 9. Piloto con usuarios | Dos participantes prueban el recorrido y registramos dónde se traban o interpretan cosas distintas. |
| 10. Evolución y PWA | Priorizamos mejoras según el piloto y decidimos qué necesidad justificaría la PWA. |

### Primera entrega técnica

Usamos dos perfiles ficticios de paseadores que ofrecen retiro en el mismo barrio. Por ejemplo, uno admite perros grandes y otro admite solo perros chicos. Una persona que necesita un paseo para un perro grande debería poder elegir al primero y explicar qué dato le permitió descartar al segundo. El tamaño sirve como ejemplo. Queda por definir qué condiciones importan en el caso elegido.

| Etapa | Trabajo | Cómo comprobamos el resultado |
| --- | --- | --- |
| 1. Definir el caso | Escribir una situación concreta, qué necesita saber el dueño y qué información debe quedar privada. Distinguir lo que declara el cuidador de lo que cuentan otros dueños. | Con los dos perfiles de ejemplo se puede justificar una elección y señalar qué falta averiguar. |
| 2. Diseño | Bocetar listado, detalle y navegación de vuelta. Incluir un perfil sin reseñas. | Una persona puede justificar su elección y distinguir la ausencia de reseñas de una mala calificación. |
| 3. Frontend | Pasar el boceto a React con ejemplos locales, primero estáticos y luego navegables. | Desde el celular y con teclado se puede pasar del listado al detalle, volver y comparar. |
| 4. Conectar la web al servidor | Acordar qué datos públicos devuelve la API y cómo comunica errores. Mover los ejemplos a FastAPI y eliminar la copia local del cliente. Documentar cómo iniciar ambos en local. | El navegador distingue la carga y un listado vacío. Si el perfil no existe, se puede volver al listado. Si el servicio falla, se puede reintentar. |
| 5. Guardar los perfiles | Elegir quién mantiene el esquema. Crear la primera migración, es decir, el cambio versionado que permite preparar una base vacía. Cargar los ejemplos en una base de prueba y hacer que el servicio los consulte. | Cambiar una condición en la base y recargar el detalle. El cambio aparece en la web sin editar el frontend y se conserva después de reiniciar el servidor. |

El diseño incluye la navegación, la jerarquía de información y la identidad visual inicial. Al llevarlo a React, practicar componentes, propiedades, estado y renderizado. En la etapa 4, inspeccionar una petición HTTP en el navegador y relacionar los campos de la respuesta con lo que se ve en el perfil.

#### Cómo viaja un dato

```mermaid
sequenceDiagram
    actor D as Dueño
    participant R as React
    participant Q as TanStack Query
    participant F as FastAPI
    participant P as Postgres
    D->>R: Abre un perfil
    R->>Q: Solicita los datos del cuidador
    Q->>F: Envía la consulta HTTP
    F->>P: Consulta el perfil mediante la capa de acceso a datos
    P-->>F: Devuelve el registro
    F-->>Q: Responde en JSON solo con campos públicos
    Q-->>R: Actualiza los datos de la vista
    R-->>D: Muestra las condiciones de cuidado
```

Cuando el dueño abre un perfil, el **frontend** pide sus datos a la **API**, la interfaz a través de la cual la web se comunica con el servidor. El **backend** consulta la base, selecciona qué información puede devolver y responde. El navegador muestra las condiciones recibidas. Para comprobar la privacidad, revisamos también la respuesta de la API. Un dato privado que llega al navegador sigue expuesto aunque la pantalla lo oculte.

**Ejercicio de aprendizaje.** Cambiar solo en la base la condición de Ana de «admite perros grandes» a «solo perros chicos». Si la pantalla sigue igual, mirar la respuesta en la pestaña Red del navegador. Si la respuesta ya cambió, revisar cómo React muestra el dato. Si devuelve el valor anterior, revisar qué consultó FastAPI y a qué base se conectó. Si no hubo una petición nueva, revisar cuándo se actualiza la consulta.

Al cerrar esta entrega, otra persona debería poder seguir los pasos de los README de [frontend](../frontend/README.md) y [backend](../backend/README.md) para reproducir el ejemplo. Estos archivos se completarán al implementar cada parte.

#### Etapa 6. Primer despliegue de prueba

Una vez comprobada la persistencia, ensayar el despliegue con datos ficticios en un entorno separado. Abrir la web desde otro dispositivo, comprobar que consulta la API desplegada y repetir el cambio de condición. Esto permite detectar errores de configuración antes de agregar sesiones. El piloto con participantes llega en la etapa 9. Revisar las variables de entorno, la comunicación entre servicios y los registros de errores sin exponer datos privados.

### Primera versión para probar con dos personas

En las etapas 7 a 9 probamos una solicitud de paseo en la web. La aceptación confirma la [reserva](#solicitudes-y-cupos). Queda por acordar cómo se confirma el lugar de encuentro.

| Etapa | Qué se agrega sobre la anterior | Prueba de aceptación propuesta |
| --- | --- | --- |
| 7. Cuenta y publicación | El cuidador se registra, inicia sesión, edita sus condiciones y publica el perfil. El dueño puede consultar el perfil publicado. | Con otra cuenta se puede leer lo publicado. El servidor impide modificar un perfil ajeno incluso si se intenta hacerlo desde fuera de la interfaz. |
| 8a. Envío de una solicitud | El dueño identificado elige paseador, modalidad y una o varias de sus mascotas. Indica si solicita el paseo para ahora o para una fecha y hora, y cómo se coordinará el encuentro. El servidor valida y guarda el pedido. | El dueño ve el pedido pendiente y el cuidador elegido lo recibe. Un horario inválido se puede corregir. Un doble clic al enviar crea un solo pedido. |
| 8b. Respuesta del cuidador | El paseador acepta si hay disponibilidad para las mascotas seleccionadas o rechaza el pedido. El dueño consulta el resultado al volver a abrir la web. | En dos sesiones independientes, ambas personas ven la misma respuesta después de recargar. Una tercera cuenta no puede leer ni responder el pedido. |
| 9. Piloto web | Publicar una versión de prueba con datos ficticios y cuentas separadas. Dar a cada participante una tarea, sin indicarle qué botones usar. | El dueño y el cuidador completan el recorrido desde dispositivos distintos. Se registra dónde se trabaron y si entendieron qué quedó acordado. |

#### Guion para probar la versión completa

1. Ana publica que pasea perros grandes y ofrece retiro en el barrio de Bruno, en Bahía Blanca. Bruno busca un paseo para su perro grande el sábado por la mañana. Entra desde el celular, compara los dos perfiles y elige a Ana.
2. Bruno envía el pedido. Antes de que Ana responda, Bruno cierra la sesión y vuelve a entrar. El pedido sigue pendiente.
3. Ana lo acepta desde otro dispositivo. Bruno recarga y ve la reserva confirmada para el perro y horario elegidos. Comprobamos que el cupo ocupado se cuenta una sola vez. Repetimos con otro pedido que Ana rechaza y verificamos que el primero conserve su respuesta.
4. Probamos con una cuenta ajena y verificamos que el servidor le niegue el acceso a ambos pedidos.

### Etapa 10. Evolución y PWA

Con los resultados del piloto, priorizar las siguientes entregas. Si cuesta encontrar a alguien disponible, evaluar filtros por fecha y zona. Si el problema es la confianza, adelantar las reseñas de servicios realizados. Para decidir si conviene una aplicación web progresiva (PWA), identificar primero qué necesita hacer el usuario, por ejemplo instalar la web en su celular. Las notificaciones también se evaluarán si las personas no advierten las respuestas a tiempo.

#### Del piloto a producción

Antes de abrir el servicio a usuarios reales, resolver la verificación de cuidadores, la visibilidad de los datos personales y cómo pedir ayuda o cancelar. Preparar un entorno de producción separado, registrar errores sin datos privados y ensayar tanto la restauración de una copia de la base como la vuelta a la versión anterior. Empezar con un grupo limitado y medir cuántos pedidos reciben respuesta y cuánto tardan.

## 5. Cómo vamos a trabajar durante el desarrollo

Vamos a relacionar los conceptos nuevos con la experiencia previa en Python, SQL, pipelines y despliegues. Por ejemplo, al conectar React y FastAPI podemos seguir un campo desde su origen hasta su consumidor, igual que al revisar la salida de un pipeline de datos.

### Ciclo de trabajo por incremento

1. Explicar el problema y qué debería poder hacer el usuario.
2. Presentar los conceptos que se necesitan para resolverlo.
3. Comparar alternativas y acordar las decisiones que condicionan la implementación.
4. Implementar el cambio más pequeño que permita probar la funcionalidad.
5. Verificar el recorrido previsto, los errores relevantes y los permisos que correspondan.
6. Revisar juntos el resultado y decidir qué ajustar.
7. Documentar las decisiones, las pruebas y los pendientes, y preparar el commit.

En cada demostración, recorrer un caso exitoso y uno que pueda fallar. Anotar qué entendió el participante, qué quedó sin resolver y cuál es el cambio más pequeño que permitiría comprobarlo. Por ejemplo, si el dueño descarta un perfil sin reseñas porque cree que tiene cero estrellas, revisar cómo se expresa esa diferencia y repetir la comparación antes de agregar filtros.

En cada entrega, automatizar la comprobación de tipos y las pruebas disponibles. Probar las reglas del negocio por separado, los permisos a través de la API y la persistencia en una base aislada. Repetir el recorrido en navegador con teclado y pantalla angosta. Al publicar el piloto, ejecutar esas comprobaciones también sobre la versión desplegada con datos de prueba.

## 6. Por dónde empezamos

**Etapa 1. Definición del producto y alcance del MVP.** El producto mínimo viable es la primera versión que permite comprobar si el dueño y el cuidador pueden resolver una necesidad real de cuidado.

### Modelo de servicio

El 21 de diciembre de 2026 se acordó comenzar con **paseos de perros en Bahía Blanca, provincia de Buenos Aires, Argentina**. La cobertura debe poder ampliarse a otras ciudades sin cambiar las reglas del paseo. Más adelante se evaluará incorporar otras especies.

La web actúa como intermediaria. El dueño envía una solicitud y el paseador la acepta o rechaza por la web. El MVP queda sin procesamiento de pagos ni comisiones. Se prevé evolucionar hacia un marketplace transaccional. Al aceptar, el paseador confirma el servicio y compromete disponibilidad.

Después de los paseos incorporaremos el cuidado por horas en casa del cuidador. La guardería diurna y el alojamiento de uno o varios días ampliarán la duración de las estadías en ese domicilio. También se contemplan visitas y cuidado en casa del dueño, si este la ofrece para su propia mascota, y otras modalidades que surjan durante el desarrollo.

### Perfiles y condiciones del paseo

Una misma cuenta puede actuar como dueña y cuidadora. Cada dueño tiene un único perfil desde el que se pueden consultar los perfiles de sus mascotas. Cada perro tiene su propia ficha con fotos, raza, tamaño, edad y estado. La intención es que ambas partes puedan conocerse y evaluar la compatibilidad antes de acordar el paseo. Falta precisar qué incluye el estado y qué información se verifica.

**Prueba propuesta.** Ana ofrece paseos y tiene dos perros. Desde la misma cuenta puede solicitar un paseo como dueña. Al consultar su perfil de dueña se distinguen los dos perros y se puede abrir la ficha de cada uno sin mezclar sus datos.

| Decisión | Funcionamiento acordado |
| --- | --- |
| Compañía | El [paseador](../GLOSSARY.md) puede ofrecer paseos individuales, grupales o ambos y variar su oferta. El dueño elige entre las opciones disponibles. |
| Entrega y devolución | El paseador puede ofrecer retiro y devolución a domicilio, un punto de encuentro que él establece o ambas opciones. Puede coordinar una alternativa distinta para cada perro según la zona y el recorrido. |
| Momento | El dueño puede pedir un paseo para ahora o programarlo para un día y horario concretos. En ambos casos el paseador debe responder a la solicitud. |
| Frecuencia | Empezamos con paseos puntuales. Los pedidos que se repiten con una frecuencia acordada quedan para una etapa posterior. |

**Ejemplo de coordinación.** Ana pasa cerca de la casa de Bruno y puede retirar y devolver allí a su perro. Para otro dueño que vive lejos de ese recorrido, propone encontrarse en una plaza. Falta decidir cómo mostrar la cobertura y cómo acordar un cambio de punto después del pedido.

### Solicitudes y cupos

Desde el MVP se admiten paseos individuales y grupales. Al contratar, el dueño selecciona una o varias mascotas de su perfil. Puede solicitar otro paseo simultáneo o posterior para las que dejó fuera. La disponibilidad se controla por mascota y por paseador. Una reserva de dos perros ocupa dos lugares aunque haya una sola solicitud.

El dueño expresa su conformidad al enviar la solicitud. Cuando el paseador la acepta, la reserva queda confirmada para las mascotas y el horario acordados. Ambas partes pueden pasar directamente a la coordinación del servicio. Si el paseador rechaza, el pedido no genera una reserva.

Los dueños pueden consultar qué mascotas tienen reserva para ese paseo y cuáles están actualmente a cargo del paseador. Cada mascota enlaza a su ficha según los permisos de quien consulta. Al iniciar el paseo, la misma mascota sigue ocupando un solo lugar.

**Casos de prueba propuestos para la etapa 8**

| Situación | Resultado esperado |
| --- | --- |
| Bruno tiene tres perros. Pide un paseo grupal para Luna y Milo con Ana, que tiene tres lugares libres. | Al aceptar Ana, queda un lugar. Solo Luna y Milo aparecen en ese paseo. Bruno puede pedir otro paseo para Tito mientras los dos están paseando. |
| Dos paseadores intentan confirmar a Luna en horarios superpuestos. | Solo una reserva puede quedar confirmada para Luna en ese intervalo. |
| Dos solicitudes de un perro compiten por el último lugar del grupo. | Se confirma una sola. La otra parte debe poder identificar que ya no hay cupo. |
| Un dueño consulta las mascotas de un grupo al que podría sumarse. | Puede abrir las fichas permitidas sin acceder a los pedidos ajenos, datos sensibles ni domicilios. |

Queda por definir si un paseo individual permite varios perros de un mismo dueño, cómo se fijan duración y capacidad, qué ocurre si solo hay lugar para parte del pedido y cuándo se libera un cupo por cancelación.

### Visibilidad de los perfiles

| Información | Quién puede consultarla |
| --- | --- |
| Versión reducida del perfil del cuidador, servicios y reseñas | Visitantes y usuarios registrados. Falta acordar los campos públicos del perfil. |
| Perfiles de dueño y de mascotas | Usuarios registrados, con las restricciones de las filas siguientes. |
| Datos médicos o conductuales sensibles de las mascotas | Además del dueño, el cuidador involucrado en la solicitud correspondiente. |
| Domicilio exacto | Se comparte con la contraparte tras la aceptación, solo si el servicio lo requiere. |

Para probarlo, abrir el mismo perfil como visitante, como dueño registrado ajeno al pedido y como paseador involucrado. Comprobar también qué datos devuelve la API en cada caso. El enlace desde un grupo debe respetar los mismos permisos que el acceso directo a la ficha.

### Coordinación y pagos

Después de confirmar, el dueño quiere poder seguir la llegada del paseador, consultar su ubicación y conocer el tiempo estimado hasta el retiro. Falta definir qué parte se incluye en el piloto, quién ve la ubicación y durante qué intervalo.

Para la futura etapa transaccional se contemplan dos momentos alternativos para cobrar al dueño, al contratar o al entregar el perro al paseador. El paseador recibiría el dinero al finalizar el servicio, una vez devuelto el perro. Queda por definir cómo se comprueba la devolución. El piloto sigue sin procesar pagos.

### Primera comparación

> Hipótesis para la primera comparación. Bruno necesita que retiren a su perro grande en su barrio. Ambos paseadores ofrecen retiro allí, pero solo Ana admite perros grandes. ¿Puede Bruno elegirla desde el celular y explicar qué dato le permitió decidir?

### Antes de programar

1. Pedirle a un dueño que reconstruya la última vez que necesitó cuidado. ¿Cómo encontró a alguien? ¿A quién descartó y por qué? ¿Qué tuvo que preguntar por mensaje?
2. Pedirle a un cuidador que cuente el último pedido que rechazó o que requirió aclaraciones. ¿Qué información le faltaba para responder?
3. Elegir una situación y escribir qué necesita saber cada parte, qué puede mostrarse en público y qué queda pendiente. Si todavía no hay entrevistas, marcar el caso como hipótesis para probarlo con los primeros participantes.

Cerramos la etapa 1 cuando podamos describir el caso elegido, los datos que permiten comparar dos perfiles, cómo se solicita el servicio y qué resultado marca el final de la primera prueba. Las decisiones posteriores se resuelven cuando afecten la siguiente entrega.

### Decisiones que pueden cambiar el recorrido

| Momento | Qué resolver | Qué cambia |
| --- | --- | --- |
| Antes del boceto | ¿Qué datos permiten comparar paseadores? ¿Cómo se distingue el retiro disponible del que requiere consulta? | Define qué se muestra sobre la zona, las condiciones del paseo y el encuentro. |
| Antes de publicar perfiles | ¿Qué datos declara el cuidador, cuáles se comprueban y quién los comprueba? | Determina qué se puede presentar como verificado y cómo se habilita una publicación. |
| Antes de implementar el envío | ¿Qué información de zona necesita el paseador para responder antes de conocer el domicilio exacto? | Define qué información viaja en la solicitud y quién puede verla. |
| Antes de aceptar pedidos | ¿Cómo se fija el cupo de cada paseo y cómo se gestionan los cambios y cancelaciones? | Incluir disponibilidad, pedidos simultáneos y cancelación antes del piloto. Probar dos aceptaciones para el último cupo. |
| Antes de incorporar reseñas reales | ¿Cómo se confirma que el cuidado ocurrió y quién puede opinar? | Si se exigen reseñas de cuidados realizados, incorporar el cierre del servicio y comprobar que un pedido rechazado no habilite una reseña. |

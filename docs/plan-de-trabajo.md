# Plan de trabajo de pet-app

**Plan aprobado el 12 de diciembre de 2026.** Vamos a desarrollar una funcionalidad por vez, desde la decisión del usuario hasta la prueba de que funciona de punta a punta. La primera será comparar dos perfiles de cuidadores. Empezamos por definir el caso y bocetar la experiencia. Después conectamos esas mismas vistas en React con FastAPI y Postgres.

El producto contempla el cuidado por unas horas y durante un viaje. La modalidad inicial, el lugar del cuidado y el modo de contacto siguen abiertos. Los [acuerdos del proyecto](../harness/memory/proyecto.md) mantienen vigente el stack original.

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

En un corte vertical seguimos una acción a través de las capas que necesita. El siguiente ejemplo supone que las solicitudes se resuelven dentro de la web. La publicación de una reseña dependerá de cómo se confirme que el cuidado ocurrió.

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
| Drizzle ORM | Revisar compatibilidad | Antes de la etapa 5. Acordar cómo accede Python a los datos. |
| Drizzle Kit | Evaluar junto con el ORM | Etapa 5. Mantener un único historial de migraciones. |
| [Docker](https://docs.railway.com/builds/dockerfiles) | Mantener | Etapa 6. Empaquetar los servicios para el primer despliegue. |
| [Railway](https://docs.railway.com/deployments/monorepo) | Mantener | Etapa 6. Evaluar dos servicios, uno por directorio, y separar la configuración pública de las credenciales privadas. |
| Supabase Auth o Better Auth | Elegir proveedor | Etapa 7. Identificar al usuario antes de permitir acciones privadas. |
| [React Hook Form](https://react-hook-form.com/get-started) | Mantener | Desde el primer formulario. Gestionar campos y errores al editar el perfil o enviar un pedido. |
| [Zustand](https://zustand.docs.pmnd.rs/learn/getting-started/introduction) | Condicionado a la necesidad | Si hay estado complejo exclusivo del cliente, como un borrador compartido entre vistas. Mantener las interacciones simples en React y los perfiles remotos en TanStack Query. |
| Workbox | Condicionado a la necesidad | Etapa 10. Evaluar el uso de un service worker para el funcionamiento sin conexión. |
| Lighthouse | Revisar alcance | Auditar rendimiento y accesibilidad desde que exista una web ejecutable. |

### Qué resolver antes de la primera migración

Un ORM permite consultar tablas desde el lenguaje de la aplicación. Una migración registra un cambio en la estructura de esas tablas. [Drizzle ORM](https://orm.drizzle.team/docs/overview) trabaja en TypeScript. FastAPI ejecuta Python, por lo que el servicio no puede importar Drizzle directamente para consultar perfiles. [Drizzle Kit](https://orm.drizzle.team/docs/drizzle-kit-generate) sí puede generar SQL y [aplicarlo](https://orm.drizzle.team/docs/drizzle-kit-migrate) por separado.

| Alternativa para discutir | Ventaja | Costo |
| --- | --- | --- |
| Definir el esquema con Drizzle en TypeScript, migrar con Drizzle Kit y consultar con un controlador de PostgreSQL en Python. | Conserva las herramientas previstas para el esquema y las migraciones. | Cambia el papel previsto de Drizzle ORM. Hay que mantener las consultas Python compatibles con el esquema TypeScript. |
| Usar [SQLAlchemy](https://docs.sqlalchemy.org/en/20/dialects/postgresql.html) y [Alembic](https://alembic.sqlalchemy.org/en/latest/) en el backend. | Permite trabajar en Python tanto para consultar como para migrar. | Reemplaza Drizzle ORM y Drizzle Kit. Hay que aprender el flujo de migraciones de Alembic. |

Evaluaría primero la segunda alternativa para mantener juntos el esquema y las consultas en Python. Ambas requieren aprobación antes de cambiar el uso previsto de Drizzle. Podemos completar las etapas 1 a 4 sin elegir. La prueba de la opción elegida será crear una base vacía desde un solo historial de migraciones, cargar los dos perfiles y leerlos desde la web.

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
| 8. Solicitudes de cuidado | El dueño y el cuidador completan el intercambio por el canal acordado. |
| 9. Piloto con usuarios | Dos participantes prueban el recorrido y registramos dónde se traban o interpretan cosas distintas. |
| 10. Evolución y PWA | Priorizamos mejoras según el piloto y decidimos qué necesidad justificaría la PWA. |

### Primera entrega técnica

Usamos dos perfiles ficticios con condiciones distintas. Por ejemplo, uno admite perros grandes y otro admite solo perros chicos. Una persona que necesita cuidado para un perro grande debería poder elegir al primero y explicar qué dato le permitió descartar al segundo. El tamaño sirve como ejemplo. Queda por definir qué condiciones importan en el caso elegido.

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

Para probar las etapas 7 a 9 usamos como ejemplo un cuidado de unas horas con solicitud y respuesta dentro de la web. Queda por acordar el canal, qué compromiso implica aceptar y cómo coordinan los detalles del encuentro.

| Etapa | Qué se agrega sobre la anterior | Prueba de aceptación propuesta |
| --- | --- | --- |
| 7. Cuenta y publicación | El cuidador se registra, inicia sesión, edita sus condiciones y publica el perfil. El dueño puede consultar el perfil publicado. | Con otra cuenta se puede leer lo publicado. El servidor impide modificar un perfil ajeno incluso si se intenta hacerlo desde fuera de la interfaz. |
| 8a. Envío de una solicitud | El dueño identificado elige un perfil, indica cuándo necesita el cuidado y aporta los datos acordados de su mascota. El servidor valida y guarda el pedido. | El dueño ve el pedido pendiente y el cuidador elegido lo recibe. Un horario inválido se puede corregir. Un doble clic al enviar crea un solo pedido. |
| 8b. Respuesta del cuidador | El cuidador revisa sus pedidos y acepta o rechaza. El dueño consulta el resultado al volver a abrir la web. | En dos sesiones independientes, ambas personas ven la misma respuesta después de recargar. Una tercera cuenta no puede leer ni responder el pedido. |
| 9. Piloto web | Publicar una versión de prueba con datos ficticios y cuentas separadas. Dar a cada participante una tarea, sin indicarle qué botones usar. | El dueño y el cuidador completan el recorrido desde dispositivos distintos. Se registra dónde se trabaron y si entendieron qué quedó acordado. |

#### Guion para probar la versión completa

1. Ana publica que cuida perros grandes. Bruno necesita cuidado para su perro el próximo sábado de 14 a 18. Entra desde el celular, compara los dos perfiles y elige a Ana.
2. Bruno envía el pedido. Antes de que Ana responda, Bruno cierra la sesión y vuelve a entrar. El pedido sigue pendiente.
3. Ana lo acepta desde otro dispositivo. Bruno recarga y ve la respuesta para ese mismo horario. Repetimos con otro pedido que Ana rechaza y verificamos que el primero conserve su respuesta.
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

> Hipótesis inicial. Un dueño necesita que alguien cuide a su perro durante una tarde. Compara cuidadores, elige uno, solicita el servicio y recibe una respuesta.

### Primera decisión sobre la modalidad

| Opción | Modalidad | Qué cambia en el primer recorrido |
| --- | --- | --- |
| A | El dueño lleva a su mascota a casa del cuidador por unas horas. | Comparar las condiciones del lugar y los horarios de entrega y retiro. |
| B | El cuidador se traslada al domicilio del dueño por unas horas. | Averiguar si cubre la zona y cómo se coordina la visita. |
| C | La mascota se queda con el cuidador durante varios días. | Contemplar noches, ingreso, retiro y condiciones de alojamiento. |
| D | Incluir las tres modalidades desde el comienzo. | Distinguir los servicios y validar un recorrido completo por modalidad. |

La recomendación inicial es la opción A. La elección sigue abierta. Permite probar compatibilidad sin resolver pernoctes. Si los relatos muestran que el problema más frecuente es encontrar a alguien que se traslade, el primer boceto debería mostrar la zona que cubre cada cuidador. Si predominan los viajes, conviene empezar por una estadía.

### Antes de programar

1. Pedirle a un dueño que reconstruya la última vez que necesitó cuidado. ¿Cómo encontró a alguien? ¿A quién descartó y por qué? ¿Qué tuvo que preguntar por mensaje?
2. Pedirle a un cuidador que cuente el último pedido que rechazó o que requirió aclaraciones. ¿Qué información le faltaba para responder?
3. Elegir una situación y escribir qué necesita saber cada parte, qué puede mostrarse en público y qué queda pendiente. Si todavía no hay entrevistas, marcar el caso como hipótesis para probarlo con los primeros participantes.

Cerramos la etapa 1 cuando podamos describir el caso elegido, los datos que permiten comparar dos perfiles, cómo se solicita el servicio y qué resultado marca el final de la primera prueba. Las decisiones posteriores se resuelven cuando afecten la siguiente entrega.

### Decisiones que pueden cambiar el recorrido

| Momento | Qué resolver | Qué cambia |
| --- | --- | --- |
| Antes del boceto | ¿Dónde ocurre el cuidado y qué condiciones permiten decidir si el servicio sirve? | Cambian los datos a comparar. Por ejemplo, si el cuidador se traslada, importa saber si llega a la zona del dueño. |
| Antes de publicar perfiles | ¿Qué datos declara el cuidador, cuáles se comprueban y quién los comprueba? | Determina qué se puede presentar como verificado y cómo se habilita una publicación. |
| Antes de implementar el envío | ¿Se coordina fuera de la web o se envía una solicitud dentro de ella? | Si se elige contacto externo, el envío y la respuesta de la etapa 8 se reemplazan por un contacto autorizado. La prueba termina cuando se abre el canal acordado. |
| Antes de aceptar pedidos | ¿Aceptar compromete un horario? ¿Cuántas mascotas admite el cuidador a la vez? | Si hay reserva, incluir disponibilidad, pedidos simultáneos y cancelación antes del piloto. Probar dos aceptaciones para el último cupo. |
| Antes de incorporar reseñas reales | ¿Cómo se confirma que el cuidado ocurrió y quién puede opinar? | Si se exigen reseñas de cuidados realizados, incorporar el cierre del servicio y comprobar que un pedido rechazado no habilite una reseña. |

Si se priorizan viajes, probar desde el primer boceto una estadía que cruza varias noches. Definir los horarios de ingreso y retiro y las condiciones de alojamiento. Si se incluyen ambas modalidades, repetir el recorrido completo con un ejemplo de cada una.

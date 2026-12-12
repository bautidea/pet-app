# Plan de trabajo de pet-app

La primera entrega técnica permitirá que un dueño consulte el perfil de un cuidador desde el navegador y vea las condiciones guardadas en la base de datos. Esa consulta sirve para probar la conexión entre las partes de la aplicación antes de incorporar cuentas y acciones privadas.

El producto apunta a resolver el cuidado temporal de mascotas, tanto por unas horas como durante un viaje. Los [acuerdos del proyecto](../harness/memory/proyecto.md) distinguen el stack de referencia de las decisiones pendientes. El orden de trabajo que sigue es una propuesta.

## Primera entrega técnica

Usamos dos perfiles ficticios con condiciones distintas. Por ejemplo, uno admite perros grandes y otro admite solo perros chicos. Una persona que necesita cuidado para un perro grande debería poder elegir al primero y explicar qué dato le permitió descartar al segundo. El tamaño es un ejemplo para probar la idea, queda por definir qué condiciones importan en el caso elegido.

| Paso | Trabajo | Cómo comprobamos el resultado |
| --- | --- | --- |
| 1. Definir el caso | Escribir una situación concreta, qué necesita saber el dueño y qué información debe quedar privada. Distinguir lo que declara el cuidador de lo que cuentan otros dueños. | Con los dos perfiles de ejemplo se puede justificar una elección y señalar qué falta averiguar. |
| 2. Probar la lectura | Preparar un boceto navegable con datos ficticios. Incluir un perfil sin reseñas. | Desde el celular se puede pasar del listado al detalle, volver y comparar. La ausencia de reseñas se entiende y se distingue de una mala calificación. |
| 3. Conectar la web al servidor | Acordar los datos públicos y los errores de la consulta. Crear el cliente web y el servicio que entrega los dos ejemplos. Documentar cómo iniciar ambos en local. | El navegador pide el perfil al servidor. Si el perfil no existe, se puede volver al listado. Si el servicio falla, se puede reintentar. |
| 4. Guardar los perfiles | Elegir quién mantiene el esquema. Crear la primera migración, es decir, el cambio versionado que permite preparar una base vacía. Cargar los ejemplos en una base de prueba y hacer que el servicio los consulte. | Cambiar una condición en la base y recargar el detalle. El cambio aparece en la web sin editar el frontend y se conserva después de reiniciar el servidor. |

### Cómo viaja un dato

Cuando el dueño abre un perfil, el **frontend** pide sus datos a la **API**, la interfaz a través de la cual la web se comunica con el servidor. El **backend** consulta la base, selecciona qué información puede devolver y responde. El navegador muestra las condiciones recibidas. Para comprobar la privacidad, revisamos también la respuesta de la API. Un dato privado que llega al navegador sigue expuesto aunque la pantalla lo oculte.

Al cerrar esta entrega, otra persona debería poder seguir los pasos de los README de [frontend](../frontend/README.md) y [backend](../backend/README.md) para reproducir el ejemplo. Estos archivos se completarán al implementar cada parte.

## Primera versión para probar con dos personas

Propongo empezar con un cuidado de unas horas. El dueño elige a un cuidador y le envía una solicitud. El cuidador responde en la web y el dueño consulta la respuesta. Así podemos comprobar si ambas personas logran coordinarse. Queda por acordar qué compromiso implica aceptar y cómo coordinan los detalles del encuentro.

| Entrega | Qué se agrega sobre la anterior | Prueba de aceptación propuesta |
| --- | --- | --- |
| 5. Cuenta y publicación | El cuidador inicia sesión, edita sus condiciones y publica el perfil. El dueño puede consultar el perfil publicado. | Con otra cuenta se puede leer lo publicado. El servidor impide modificar un perfil ajeno incluso si se intenta hacerlo desde fuera de la interfaz. |
| 6. Envío de una solicitud | El dueño identificado elige un perfil, indica cuándo necesita el cuidado y aporta los datos acordados de su mascota. El servidor valida y guarda el pedido. | El dueño ve el pedido pendiente y el cuidador elegido lo recibe. Un horario inválido se puede corregir. Un doble clic al enviar crea un solo pedido. |
| 7. Respuesta del cuidador | El cuidador revisa sus pedidos y acepta o rechaza. El dueño consulta el resultado al volver a abrir la web. | En dos sesiones independientes, ambas personas ven la misma respuesta después de recargar. Una tercera cuenta no puede leer ni responder el pedido. |
| 8. Piloto web | Publicar una versión de prueba con datos ficticios y cuentas separadas. Dar a cada participante una tarea, sin indicarle qué botones usar. | El dueño y el cuidador completan el recorrido desde dispositivos distintos. Se registra dónde se trabaron y si entendieron qué quedó acordado. |

### Guion para probar la versión completa

1. Ana publica que cuida perros grandes. Bruno necesita cuidado para su perro el próximo sábado de 14 a 18. Entra desde el celular, compara los dos perfiles y elige a Ana.
2. Bruno envía el pedido. Antes de que Ana responda, Bruno cierra la sesión y vuelve a entrar. El pedido sigue pendiente.
3. Ana lo acepta desde otro dispositivo. Bruno recarga y ve la respuesta para ese mismo horario. Repetimos con otro pedido que Ana rechaza y verificamos que el primero conserve su respuesta.
4. Probamos con una cuenta ajena y verificamos que el servidor le niegue el acceso a ambos pedidos.

### Decisiones que pueden cambiar el recorrido

| Momento | Qué resolver | Qué cambia |
| --- | --- | --- |
| Antes del boceto | ¿Dónde ocurre el cuidado y qué condiciones permiten decidir si el servicio sirve? | Cambian los datos a comparar. Por ejemplo, si el cuidador se traslada, importa saber si llega a la zona del dueño. |
| Antes de publicar perfiles | ¿Qué datos declara el cuidador, cuáles se comprueban y quién los comprueba? | Determina qué se puede presentar como verificado y cómo se habilita una publicación. |
| Antes de implementar el envío | ¿Se coordina fuera de la web o se envía una solicitud dentro de ella? | Si se elige contacto externo, los pasos 6 y 7 se reemplazan por un contacto autorizado. La prueba termina cuando se abre el canal acordado. |
| Antes de aceptar pedidos | ¿Aceptar compromete un horario? ¿Cuántas mascotas admite el cuidador a la vez? | Si hay reserva, incluir disponibilidad, pedidos simultáneos y cancelación antes del piloto. Probar dos aceptaciones para el último cupo. |
| Antes de incorporar reseñas reales | ¿Cómo se confirma que el cuidado ocurrió y quién puede opinar? | Si se exigen reseñas de cuidados realizados, incorporar el cierre del servicio y comprobar que un pedido rechazado no habilite una reseña. |

Si se priorizan viajes, probar desde el primer boceto una estadía que cruza varias noches. Definir los horarios de ingreso y retiro y las condiciones de alojamiento. Si se incluyen ambas modalidades, repetir el recorrido completo con un ejemplo de cada una.

## Decisiones técnicas por entrega

Los [lineamientos originales](../harness/contexto-inicial-me.md) definen el stack. Cada entrega incorpora solo las herramientas que necesita.

| Necesidad | Herramientas previstas y decisiones pendientes |
| --- | --- |
| Mostrar y consultar perfiles | Empezar con Vite, React y TypeScript para la web y una API en Python con FastAPI. Agregar componentes compartidos cuando se repitan patrones de interfaz. |
| Conservar los datos | Usar Supabase Postgres. Antes del primer cambio de esquema, definir cómo integrar Drizzle ORM con el backend en Python y desde dónde ejecutar Drizzle Kit para mantener un único historial de migraciones. |
| Reconocer al usuario | Evaluar Supabase Auth y Better Auth según quién administra la sesión y cómo la valida la API. Probar el cierre de sesión y el acceso a recursos ajenos. |
| Editar y consultar solicitudes | Usar React Hook Form para los formularios y TanStack Query para los datos del servidor. Reservar Zustand para el estado exclusivo del cliente que requiera coordinación compleja o quede fuera del alcance de TanStack Query. |
| Distribuir la versión de prueba | Definir cómo desplegar la web y la API en Railway con Docker. Separar la configuración de la web, la API y la base de pruebas. |

## Del piloto a producción

En cada entrega, automatizar la comprobación de tipos y las pruebas disponibles. Probar las reglas del negocio por separado, los permisos a través de la API y la persistencia en una base aislada. Repetir el recorrido en navegador con teclado y pantalla angosta. Al publicar el piloto, ejecutar esas comprobaciones también sobre la versión desplegada con datos de prueba.

Antes de abrir el servicio a usuarios reales, resolver la verificación de cuidadores, la visibilidad de los datos personales y cómo pedir ayuda o cancelar. Preparar un entorno de producción separado, registrar errores sin datos privados y ensayar tanto la restauración de una copia de la base como la vuelta a la versión anterior. Empezar con un grupo limitado y medir cuántos pedidos reciben respuesta y cuánto tardan.

Con los resultados del piloto, priorizar las siguientes entregas. Si cuesta encontrar a alguien disponible, evaluar filtros por fecha y zona. Si el problema es la confianza, adelantar las reseñas de servicios realizados. Para decidir si conviene una aplicación web progresiva (PWA), identificar primero qué necesita hacer el usuario, por ejemplo instalar la web en su celular.

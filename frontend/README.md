# Frontend de pet-app

El frontend será la parte de la aplicación que el dueño usará para comparar cuidadores desde el navegador. El primer boceto propuesto busca comprobar si puede elegir un servicio adecuado para su mascota desde el celular.

## Recorrido propuesto

1. Abrir un listado de dos cuidadores con condiciones distintas.
2. Consultar un perfil y distinguir lo que declara el cuidador de las reseñas de otros dueños.
3. Volver al listado, abrir el otro perfil y explicar qué condición permite elegir entre ambos.

En el [ejemplo del plan de trabajo](../docs/plan-de-trabajo.md#primera-entrega-técnica), el dueño tiene un perro grande. El tamaño sirve para probar la comparación. Las condiciones definitivas del perfil siguen abiertas.

## Qué comprobar en la interfaz

| Situación | Resultado esperado |
| --- | --- |
| El cuidador todavía no recibió reseñas. | El dueño puede distinguir la falta de opiniones de una calificación baja. |
| El perfil solicitado no existe. | El dueño puede volver al listado para elegir otro. |
| El servidor no responde. | La pantalla permite reintentar la consulta. |

## Estado del desarrollo

La implementación web está pendiente. La [guía de frontend](AGENTS.md) describe cómo probar el recorrido con teclado y en una pantalla angosta. El plan propone usar datos ficticios en el boceto antes de conectarlo al [backend](../backend/README.md).

El [stack previsto](../README.md#stack-tecnológico-previsto) incluye Vite, React y TypeScript. La tabla de la raíz explica cuándo usar React Hook Form, TanStack Query y Zustand.

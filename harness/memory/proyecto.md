# Acuerdos de pet-app

## Producto y forma de trabajo

El dueño necesita encontrar a alguien que cuide temporalmente a su mascota durante una salida de unas horas o un viaje programado. El caso descrito es el de un perro. El cuidador presenta su servicio en un perfil. El dueño puede evaluar lo que ofrece, en qué condiciones y qué experiencias comparten otros usuarios mediante reseñas.

El primer canal es la web. Se evalúa convertirla en una aplicación web progresiva (PWA). El desarrollo avanza en pasos que el usuario pueda seguir y verificar. Cada incorporación al stack debe responder a una necesidad del paso actual. Al explicar una decisión técnica, relacioná la herramienta con la parte del recorrido que hace posible.

## Propuestas que se evaluarán al necesitarlas

El [planteo inicial](../../README.md#contexto-inicial) reúne los candidatos. Esta tabla indica qué pregunta abre cada evaluación.

| Cuando el incremento requiera… | Propuesta y decisión pendiente |
| --- | --- |
| Implementar una pantalla | Vite, React y TypeScript para el cliente. Evaluar shadcn/ui y Tailwind CSS según los componentes necesarios. |
| Editar un formulario o consultar datos remotos | React Hook Form para formularios y TanStack Query para datos del servidor. Considerar Zustand sólo si hay estado propio del cliente cuya complejidad lo justifique. |
| Exponer datos y persistirlos | Python con FastAPI y Supabase Postgres. Al evaluar Drizzle ORM y Drizzle Kit, definir qué servicio accederá a los datos y cuál será responsable del esquema y las migraciones. |
| Identificar usuarios | Elegir entre Supabase Auth y Better Auth según los flujos de acceso requeridos y el servicio responsable de la sesión. |
| Incorporar comportamiento PWA | Definir primero qué necesita poder hacer el usuario. Workbox es candidato para la implementación y Lighthouse para las auditorías aplicables. |
| Desplegar un incremento | Evaluar Docker y Railway, incluida la distribución del frontend y el backend en servicios. |

## Decisiones de alcance abiertas

El alcance de la primera funcionalidad, los datos concretos del perfil y el mecanismo por el cual el dueño pasa de evaluar a un cuidador a solicitar el servicio quedan por definir. La búsqueda por fecha que aparece en la auditoría es una sugerencia. Antes de implementar una de estas funciones, resolver las preguntas que condicionen su comportamiento.

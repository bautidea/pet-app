## Contexto inicial

Vamos a crear una aplicación para el cuidado de mascotas.

El objetivo de la aplicación es el cuidado temporal de las mascotas. La aplicación linkea cuidadores con dueños de mascota.
Los dueños ingresan en la aplicacion cuando tienen que salir de sus casas y no tienen quien les cuide el perro (Puede ser por unas horas o por algun viaje programado). En la aplicacion hay perfiles de cuidadores (debidamente informados, con informacion necesaria para constatar el servicio que ofrecen, en que condiciones, y que calidad de persona tienen, asi como reviews de usuarios) que ofrecen sus servicios.

La aplicacion sera desarrollada en primera instancia como web, se plantea una PWA (Progressive Web App), planeo utilizar el siguiente stack (aunque no es el definitivo):

- Frontend: Vite + React+ TypeScript + React Hook Form + TanStack Query + Zustand (Cuando el estado tenemos que gestionalo nosotros, ya sea, por que se diseña una interaccion compleja o cuando el caso no es abarcado por TanStack Query. Se utiliza solamente para el estado que vive en el front end).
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

Mi experiencia en el desarrollo full-stack es poca, iniciado, por lo que se te exige explicar con claridad, relacionando conceptos y funcionalidades. Cuento con experiencia en desarrollo pero mas para la parte de Machine Learning.

El desarrollo de la aplicacion sera progresivo, sin pegar grandes saltos complejos de seguir, por lo tanto el stack se ira instalando a medida que se necesite, no se debe validar que este todo instalado desde el inicio, sino que a medida que vamos necesitando algo lo vamos agregando.

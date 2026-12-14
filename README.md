# FitGuia
# FitGuía

Plataforma SaaS de gestión integral diseñada para entrenadores personales autónomos.

## Elevator Pitch

Muchos entrenadores personales autónomos pierden horas cada semana gestionando sus clientes entre hojas de Excel dispersas, notas sueltas y mensajes de WhatsApp, lo que provoca desorden y falta de seguimiento real. **FitGuía** centraliza en una única aplicación web la gestión de clientes, la asignación de rutinas y planes nutricionales, y el registro de evolución física, permitiendo al entrenador ahorrar tiempo administrativo y ofrecer un servicio más profesional desde cualquier dispositivo.

##MVP

Para la primera versión funcional (`v1.0`) se ha priorizado el núcleo técnico y operativo del sistema:

### Funcionalidades Must-Have (Núcleo MVP)
- **Base de datos relacional:** Estructura normalizada para usuarios (entrenadores), clientes, rutinas, planes nutricionales y registros de seguimiento.
- **Autenticación y aislamiento de datos:** Registro e inicio de sesión seguro con contraseñas cifradas (`bcrypt`) y control de sesión para que cada entrenador acceda únicamente a su cartera de clientes.
- **Gestión CRUD de clientes:** Alta, consulta, edición y baja de fichas de clientes.
- **Asignación de rutinas y dietas:** Creación y vinculación de planes de entrenamiento y nutrición por cliente.
- **Seguimiento y progreso:** Registro periódico de peso, marcas y revisiones con historial cronológico por cliente.

### Funcionalidades Nice-to-Have
- Chat interno en tiempo real y notificaciones push.
- Exportación automática de rutinas y dietas a PDF.
- Gráficas avanzadas de evolución e integración con wearables.
- Pasarela de pagos para suscripciones y modo oscuro.

## Gestión del Proyecto (Kanban)

El seguimiento de tareas, historias de usuario y criterios de aceptación se gestiona de forma ágil mediante un tablero Kanban con flujo `Backlog -> To Do -> In Progress -> Review -> Done`:

- **Enlace al tablero Kanban (Trello):** 
https://trello.com/invite/b/6b1901c026ce0cd9ba7941a5/ATTI9c7a4bdf0dc2a4d1b2408dbc1a3a9d95912AECCA/fitguia-gestion-agil-mvp-🏋️

## Equipo de Desarrollo

- `[Nombre y apellidos del miembro 1]` — `@usuario-github-1`
- `[Nombre y apellidos del miembro 2]` — `@usuario-github-2`
- `[Nombre y apellidos del miembro 3]` — `@usuario-github-3`

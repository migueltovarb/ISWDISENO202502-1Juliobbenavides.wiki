# Sistema de Inscripción a Cursos Universitarios

## Visión General del Proyecto
El Sistema de Inscripción a Cursos Universitarios moderniza la gestión académica digitalizando la exploración de cursos, la inscripción de estudiantes y el pago de cursos de extensión. La plataforma está construida con Frontend en Next.js 16 + TypeScript y Backend en Spring Boot, con persistencia en MongoDB Atlas y sesión segura persistente mediante cookie HttpOnly `SESSION` (JWT). Ofrece una experiencia fluida para el estudiante y herramientas administrativas para configurar la oferta académica y consultar métricas.

## Objetivos Principales
- **Digitalizar la Inscripción:** consultar disponibilidad, cupos y horarios, e inscribirse de manera autónoma desde una interfaz web responsive.
- **Agilizar el Proceso Académico:** validar estado del curso, ocupación y ventana de fechas; confirmar inscripciones y brindar feedback inmediato en la UI.
- **Integración de Pagos en Línea (extensión):** gestionar pagos y confirmaciones de inscripción; el backend simula la pasarela y está preparado para integrar Stripe/PayU/Mercado Pago.
- **Control y Gestión Académica:** herramientas para crear/editar cursos, configurar grupos y horarios, activar/desactivar y generar reportes.

## Características y Funcionalidades Clave

### Para Estudiantes
- **Búsqueda y Consulta de Cursos:** filtros por programa, tipo (regular/extensión), periodo y texto (código/nombre).
- **Inscripción Inteligente:** evita duplicados por curso+grupo; valida curso activo y cupo disponible; actualiza ocupación de forma atómica.
- **Visualización de Horarios:** día, hora inicio/fin, salón y ocupación (`inscritosActuales/cupoMaximo`) por grupo.
- **Pagos Seguros (extensión):** acción “Pagar ahora” que registra el pago; si es aprobado, la inscripción pasa a **ACTIVA**.
- **Confirmaciones y Notificaciones:** “Inscripción confirmada”, “Pago pendiente” y “Pago aprobado” visibles en la pestaña de notificaciones y como toasts.

### Para Profesores
- El modelo soporta `profesorNombre` por grupo; puede extenderse a un panel de profesor para consulta y exportación de listas.

### Para Administradores Académicos
- **Gestión de Cursos:** crear/editar, activar/desactivar; semilla rápida de 3 cursos por programa.
- **Gestión de Secciones (Grupos):** código de grupo, profesor, cupo máximo y horarios.
- **Reportes:** métrica **Total de inscripciones** y consulta rápida desde el panel.

## Arquitectura del Sistema
- **Capa de Presentación:** Next.js 16 + TypeScript y Shadcn UI; `fetchJSON` con `credentials: include`; tabs por rol (Estudiante/Admin).
- **Capa de API/Servicios (Spring Boot):** controladores (`Auth`, `Curso`, `Inscripción`, `Pago`, `Notificación`), servicios de negocio y utilidades (`JwtUtil`, `CorsConfig`).
- **Capa de Datos:** Spring Data MongoDB + `MongoTemplate` para operaciones atómicas de cupo; colecciones `usuarios`, `cursos`, `inscripciones`, `pagos`, `notificaciones`.
- **Integraciones:** SMTP (correo). Pasarela de pago externa puede conectarse posteriormente.

## Reglas de Negocio
- **Curso inactivo:** “Inscribir” deshabilitado; no se permiten nuevas inscripciones.
- **Estados de inscripción:** `PENDIENTE_PAGO`, `ACTIVA`, `CANCELADA`, `NO_CONFIRMADA`.
- **Cupos:** incrementos/decrementos atómicos en `inscritosActuales` para evitar sobreasignación.

## Endpoints Principales
- **Autenticación:** `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, `POST /api/auth/logout`
- **Cursos:** `GET/POST/PUT /api/cursos`, `PATCH /api/cursos/{id}/activar|desactivar`, `POST /api/cursos/seed`, `POST /api/cursos/{id}/grupos/{codigoGrupo}/horarios`
- **Inscripciones:** `POST /api/inscripciones`, `GET /api/inscripciones?estudianteId=...`, `POST /api/inscripciones/cancelar`, `GET /api/inscripciones/count`
- **Pagos:** `POST /api/pagos/pagar`, `GET /api/pagos?estudianteId=...`
- **Notificaciones:** `GET /api/notificaciones?email=...`

## Puesta en Marcha Local
- **Backend:** `mvn spring-boot:run` (puerto `8080`)
- **Frontend:**
  - `cd java (1)`
  - `set NEXT_PUBLIC_API_BASE_URL=http://localhost:8080`
  - `npm run dev` (puerto `3000`)
- **Sesión:** `GET /api/auth/me` rehidrata el usuario si existe cookie `SESSION`.

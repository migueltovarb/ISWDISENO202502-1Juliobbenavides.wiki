# Sistema de Inscripción a Cursos Universitarios
Wiki del Proyecto  
Versión: 1.0  
Estado: Borrador  
Fecha: 23 de noviembre de 2025

## 1. Visión General del Proyecto
La Plataforma de Inscripciones Universitarias digitaliza y optimiza la oferta académica y el proceso de inscripción de estudiantes. Permite explorar cursos (regulares y de extensión), consultar grupos con horarios y cupos, inscribirse, pagar cursos de extensión, recibir notificaciones y administrar la oferta desde un panel para administradores.

Objetivo central: automatizar procesos académicos y mejorar la comunicación entre la universidad y los estudiantes, ofreciendo herramientas modernas, seguras y fáciles de usar, con frontend Next.js y backend Spring Boot.

## 2. Objetivos Principales
### 2.1 Objetivos Operativos
- Registro/autenticación segura de estudiantes y administradores (cookie JWT).  
- Búsqueda y filtro de cursos por nombre, código, programa, tipo y periodo.  
- Consulta de grupos, horarios y cupos con actualización de ocupación.  
- Inscripción con validaciones de ventana de fechas, estado del curso y cupo.  
- Pago y confirmación para cursos de extensión; actualización de estados.  
- Notificaciones automáticas de inscripción, pago pendiente y pago aprobado. 

### 2.2 Objetivos Administrativos
- Gestión de cursos: creación, edición, activación/desactivación.  
- Configuración de grupos y horarios (día, hora inicio/fin, salón, cupo).  
- Reportes administrativos: total de inscripciones global.  
- Escalabilidad y mantenibilidad mediante arquitectura por capas.

## 3. Características y Funcionalidades
### 3.1 Para Estudiantes
- Registro y login con correo, identificación y contraseña.  
- Exploración de cursos y filtros avanzados.  
- Consulta de detalle con grupos/horarios/cupos.  
- Inscripción a cursos regulares y de extensión.  
- Pago de cursos de extensión y confirmación automática.  
- Vista “Mis Inscripciones” con estados y acciones de cancelación.  
- Notificaciones: inscripción confirmada, pago pendiente, pago aprobado.

### 3.2 Para Administradores
- Panel de gestión de cursos (crear/editar/activar/desactivar).  
- Configuración de grupo inicial y horario desde el formulario.  
- Semilla rápida de oferta: 3 cursos por programa (Ingeniería de Software, Ingeniería de Sistemas, Ingeniería Electrónica).  
- Reportes con total de inscripciones.

## 4. Arquitectura del Sistema
Se adopta una arquitectura por capas para modularidad y mantenibilidad.

### 4.1 Capas Arquitectónicas
| Capa | Responsabilidad | Tecnologías |
|------|------------------|-------------|
| Presentación | Vistas, paneles, componentes, filtros y navegación | Next.js 16, TypeScript, Shadcn UI, Tailwind-merge |
| Servicios (Frontend) | Utilidades de red y estado de UI | `fetchJSON` con `credentials: include`, React Hooks |
| API (Backend) | Endpoints REST y validaciones | Spring Boot, Spring Web |
| Dominio/Servicios (Backend) | Reglas de negocio, ventanas, cupos, pagos y notificaciones | Servicios Spring (Auth/Curso/Inscripción/Pago/Mail) |
| Persistencia | Repositorios y operaciones atómicas sobre cupos | Spring Data MongoDB, MongoTemplate |
| Infraestructura | Seguridad, CORS, sesión y correo | JWT (cookie `SESSION`), CORS, JavaMailSender |

## 5. Módulos del Sistema
### 5.1 Gestión de Usuarios
- Registro y autenticación.  
- Roles: estudiante y administrador.  
- Persistencia de sesión entre recargas (cookie `SESSION`).

### 5.2 Gestión de Cursos
- Creación/edición con código, nombre, programa, periodo, créditos, tipo (regular/extensión) y costo (extensión).  
- Activación/desactivación (afecta oferta futura).  
- Sembrado de 3 cursos por programa.

### 5.3 Grupos y Horarios
- Grupo inicial con profesor, cupo y horarios configurables.  
- Render consistente en cards de curso (estado “Disponible/No disponible”).

### 5.4 Inscripciones y Pagos
- Inscripción con verificación de cupo y estado activo del curso.  
- Cursos regulares: activación inmediata.  
- Cursos de extensión: pendiente de pago, flujo de pago y confirmación.  
- Operación atómica de cupos (incrementos/decrementos) con MongoTemplate.

### 5.5 Notificaciones
- Inscripción confirmada (ACTIVA).  
- Pago pendiente de inscripción (PENDIENTE_PAGO).  
- Confirmación de pago (APROBADA).  
- Visualización con badges semánticos (verde/amarillo).

### 5.6 Reportes
- Métrica “Total Inscripciones” para administrador.

## 6. Alcance del Proyecto
### 6.1 Incluye
- Aplicación web completa (Next.js + Spring Boot).  
- Registro, autenticación y persistencia de sesión.  
- Gestión y búsqueda de cursos con filtros.  
- Inscripción y cancelación.  
- Pagos para cursos de extensión (simulados en backend).  
- Notificaciones y reportes.

### 6.2 No Incluye
- Aplicación móvil nativa.  
- Notificaciones por SMS.  
- Pasarela de pago externa (el backend simula el resultado).  
- Integraciones externas de terceros (ERP/CRM).  
- Moderación docente avanzada.

## 7. Tecnologías a Utilizar
- Java 17+, Spring Boot, Spring Web, Spring Data MongoDB, MongoTemplate.  
- Seguridad: JWT HS256 en cookie HttpOnly (`SESSION`).  
- Correo: JavaMailSender (SMTP proveedor).  
- Frontend: Next.js 16, TypeScript, Shadcn UI, Tailwind-merge, Fetch API.  
- Base de datos: MongoDB Atlas.  
- Herramientas Dev: pnpm/npm, Maven.

## 8. Actores y Roles
- Estudiante: explora cursos, se inscribe, paga (extensión), consulta y cancela inscripciones, recibe notificaciones.  
- Administrador: gestiona cursos, configura grupos/horarios, activa/desactiva, consulta reportes.

## 9. Requisitos No Funcionales
- Seguridad: cookies HttpOnly, CORS restringido, validaciones de datos.  
- Disponibilidad: manejo de errores y mensajes en UI.  
- Escalabilidad: operaciones atómicas de cupo y lectura eficiente de cursos.  
- Mantenibilidad: servicios y repositorios separados por dominio; tipado en TS.  
- Usabilidad: UI coherente, estados visibles y acciones contextuales.

## 10. Políticas y Reglas de Negocio
- Cursos inactivos no permiten nuevas inscripciones; botón “Inscribir” deshabilitado.  
- Las inscripciones a cursos de extensión quedan **PENDIENTE_PAGO** hasta aprobación.  
- La confirmación de pago convierte la inscripción a **ACTIVA** y registra notificación.  
- Cancelaciones válidas dentro de ventana de fechas; liberan cupos.

## 11. Endpoints Principales (Resumen)
- Autenticación: `/api/auth/register`, `/api/auth/login`, `/api/auth/me`, `/api/auth/logout`.  
- Cursos: `/api/cursos` (GET/POST/PUT), `/api/cursos/{id}/activar|desactivar`, `/api/cursos/seed`.  
- Grupos/Horarios: `/api/cursos/{id}/grupos/{codigoGrupo}/horarios`.  
- Inscripciones: `POST /api/inscripciones`, `GET /api/inscripciones?estudianteId`, `POST /api/inscripciones/cancelar`, `GET /api/inscripciones/count`.  
- Pagos: `POST /api/pagos/pagar`, `GET /api/pagos?estudianteId`.  
- Notificaciones: `GET /api/notificaciones?email`.
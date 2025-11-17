# Sistema de Inscripción a Cursos Universitarios

## Visión General del Proyecto

El Sistema de Inscripción a Cursos Universitarios es una solución integral diseñada para modernizar y optimizar la gestión académica mediante la digitalización del proceso de inscripción, consulta de horarios y pagos en línea.

El sistema se enfoca en ofrecer una experiencia fluida al estudiante a través de canales digitales, mientras provee herramientas robustas de administración académica para gestionar cursos, profesores, horarios y el procesamiento de pagos para cursos de extensión.

## Objetivos Principales

**-Digitalizar la Inscripción:** Permitir a los estudiantes consultar la disponibilidad de cursos, cupos y horarios, y realizar inscripciones de manera autónoma a través de una plataforma web responsive.

**-Agilizar el Proceso Académico:** Implementar validaciones automáticas de prerrequisitos, detección de conflictos de horario y confirmación instantánea de inscripciones.

**-Integración de Pagos en Línea:** Facilitar el pago seguro de cursos de extensión mediante la integración con pasarelas de pago certificadas (Stripe/PayU/Mercado Pago).

**-Control y Gestión Académica:** Ofrecer a los administradores herramientas para configurar cursos, gestionar profesores, definir horarios y generar reportes detallados de inscripciones y finanzas.

## Características y Funcionalidades Clave

### Para Estudiantes

**-Búsqueda y Consulta de Cursos:** Exploración en tiempo real de cursos disponibles con filtros por departamento, nivel, horario y profesor.

**-Inscripción Inteligente:** Sistema de "carrito de inscripción" con validaciones automáticas de prerrequisitos, conflictos de horario y carga académica.

**-Visualización de Horarios:** Generación automática de horario semanal personalizado con visualización por colores y exportación a PDF.

**-Pagos Seguros:** Opción de pagar en línea los cursos de extensión a través de pasarelas de pago certificadas con generación automática de factura electrónica.

**-Confirmaciones y Notificaciones:** Recepción automática de confirmaciones por correo electrónico con código único de inscripción y comprobantes de pago.

### Para Profesores

**-Consulta de Estudiantes:** Acceso a listas actualizadas de estudiantes inscritos en sus secciones.

**-Descarga de Listas:** Exportación de listas de clase en formatos PDF, Excel y CSV.

**-Notificaciones:** Alertas automáticas sobre cambios en sus asignaciones o cursos.

### Para Administradores Académicos

**-Gestión Completa de Cursos:** Creación, edición y configuración de cursos con definición de prerrequisitos, créditos y nivel académico.

**-Gestión de Secciones:** Creación de múltiples secciones por curso con asignación de horarios, aulas, profesores y cupos máximos.

**-Validaciones Automáticas:** El sistema valida conflictos de horario de profesores y disponibilidad de aulas automáticamente.

**-Reportes Académicos y Financieros:** Generación de reportes de inscripciones por curso, estadísticas de demanda, ingresos por pagos y análisis de ocupación.

## Arquitectura del Sistema

El Sistema de Inscripción a Cursos Universitarios sigue un modelo de **Arquitectura en Capas con Microservicios**, facilitando la escalabilidad, el mantenimiento y la evolución del sistema.

**Capa de Presentación:** Aplicación Web Responsive, Dashboard Administrativo construidos con React.js, Redux Toolkit y Material-UI.

**Capa de API Gateway:** Punto de entrada único con autenticación JWT, rate limiting implementado con Express.js y Nginx.

**Capa de Servicios/Lógica:** Gestión de Cursos, Inscripciones, Pagos y Notificaciones mediante microservicios independientes en Node.js.

**Capa de Datos:** Domain Layer (Entities) y Persistence Layer (Repositories) utilizando PostgreSQL como base de datos relacional y Redis para cache.

**Capa de Infraestructura:** Servidor de aplicaciones, contenedores Docker y orquestación con Kubernetes desplegado en AWS/Azure.

**Servicios Externos:** Integración con pasarelas de pago (Stripe/PayU), servicios de email (SendGrid) y SMS (Twilio).
# Historias de Usuario

---

### HU001 – Autenticación y roles

| Identificador | HU001 |
|--------------|-------|
| **Título** | _Autenticación y roles_ |
| **Descripción** | Como **estudiante o administrador**, quiero registrarme e iniciar sesión con mis credenciales para acceder al sistema de forma segura. |
| **Criterios de aceptación** | - El sistema permite login con correo, identificación y contraseña.<br>- Solo usuarios registrados pueden acceder.<br>- La sesión persiste entre recargas mediante cookie `SESSION` (JWT).<br>- Muestra mensaje de error si las credenciales son incorrectas.<br>- No es posible acceder a pantallas internas sin estar autenticado. |
| **Mockup** | [[HU001]] |
| **Autor** | Julio Bolaños |

---

### HU002 – Búsqueda de cursos

| Identificador | HU002 |
|--------------|-------|
| **Título** | _Búsqueda de cursos_ |
| **Descripción** | Como **estudiante**, quiero buscar cursos por nombre, código, programa y tipo (regular/extensión) para encontrar fácilmente las materias que puedo inscribir. |
| **Criterios de aceptación** | - Búsqueda por texto (código o nombre) desde la vista de cursos.<br>- Filtro por **programa** (Ingeniería de Software, Ingeniería de Sistemas, Ingeniería Electrónica), **tipo** (regular/extensión) y **periodo**.<br>- La tarjeta de curso muestra código, nombre, estado y si es extensión.<br>- Si no hay resultados, se muestra mensaje indicándolo. |
| **Mockup** | [[HU002]] |
| **Autor** | Julio Bolaños |

---

### HU003 – Ver grupos, horarios y cupos

| Identificador | HU003 |
|--------------|-------|
| **Título** | _Consulta de grupos, horarios y cupos_ |
| **Descripción** | Como **estudiante**, quiero ver los grupos disponibles de un curso con sus horarios y cupos para escoger el que mejor se ajuste a mi agenda. |
| **Criterios de aceptación** | - En el detalle de cada curso se listan sus **grupos**.<br>- Cada grupo muestra **día**, **hora inicio**, **hora fin** y **salón** (si aplica).<br>- Cada grupo muestra **cupo máximo** y **inscritos actuales**.<br>- Si no hay grupos activos, se indica claramente. |
| **Mockup** | [[HU003]] |
| **Autor** | Julio Bolaños |

---

### HU004 – Inscripción a cursos

| Identificador | HU004 |
|--------------|-------|
| **Título** | _Inscribirme en un curso_ |
| **Descripción** | Como **estudiante**, quiero inscribirme en un grupo con cupos disponibles para asegurar mi lugar en el curso. |
| **Criterios de aceptación** | - Selecciono un grupo con cupo disponible y confirmo la inscripción.<br>- El sistema valida cupo antes de registrar.<br>- No se permiten inscripciones duplicadas al mismo curso+grupo.<br>- Al inscribirme, el cupo del grupo **incrementa inscritosActuales** en 1.<br>- Para cursos **inactivos**, el botón Inscribir aparece deshabilitado. |
| **Mockup** | [[HU004]] |
| **Autor** | Julio Bolaños |

---

### HU005 – Ver mis inscripciones

| Identificador | HU005 |
|--------------|-------|
| **Título** | _Consulta de mis cursos inscritos_ |
| **Descripción** | Como **estudiante**, quiero ver un resumen de mis cursos inscritos con horarios y estado de la inscripción para confirmar mi carga académica. |
| **Criterios de aceptación** | - Se lista **curso**, **grupo**, **horario** y **estado** (Pendiente de pago/Activa/Cancelada).<br>- El resumen es accesible desde el menú del estudiante.<br>- Si no tengo inscripciones, se indica. |
| **Mockup** | [[HU005]] |
| **Autor** | Julio Bolaños |

---

### HU006 – Cancelación de inscripciones

| Identificador | HU006 |
|--------------|-------|
| **Título** | _Cancelar una inscripción_ |
| **Descripción** | Como **estudiante**, quiero cancelar la inscripción a un curso dentro del periodo permitido para ajustar mi horario si es necesario. |
| **Criterios de aceptación** | - Puedo cancelar una inscripción desde **Mis Inscripciones**.<br>- Solo se permiten cancelaciones dentro del rango de fechas de inscripción del curso.<br>- Al cancelar, el grupo **reduce inscritosActuales** en 1.<br>- El registro mantiene estado **CANCELADA** para historial. |
| **Mockup** | [[HU006]] |
| **Autor** | Julio Bolaños |

---

### HU007 – Pago de cursos de extensión

| Identificador | HU007 |
|--------------|-------|
| **Título** | _Pago en línea de curso de extensión_ |
| **Descripción** | Como **estudiante**, quiero pagar en línea los cursos de extensión para completar mi inscripción sin ir a la universidad. |
| **Criterios de aceptación** | - Al inscribirme en un curso **de extensión**, el estado queda **PENDIENTE_PAGO** y aparece en la pestaña Pagos con botón **Pagar ahora**.<br>- El pago genera referencia y monto, y devuelve estado **APROBADA** o **RECHAZADA**.<br>- Si el pago es **APROBADA**, la inscripción pasa a **ACTIVA** y se muestra notificación de pago aprobado.<br>- Si el pago es **RECHAZADA/CANCELADA**, la inscripción no se confirma y se notifica al estudiante. |
| **Mockup** | [[HU007]] |
| **Autor** | Julio Bolaños |

---

### HU008 – Confirmación por correo

| Identificador | HU008 |
|--------------|-------|
| **Título** | _Correo de confirmación_ |
| **Descripción** | Como **estudiante**, quiero recibir una notificación confirmación cuando me inscriba en un curso o se apruebe un pago, para tener un comprobante de la operación. |
| **Criterios de aceptación** | - Tras inscripción exitosa, se envía correo con curso, grupo y estado.<br>- Para extensión, se envía correo adicional con resultado del pago (referencia y monto).<br>- Si el envío falla, se registra en el repositorio de notificaciones con estado **FALLIDO**. |
| **Mockup** | [[HU008]] |
| **Autor** | Julio Bolaños |

---

### HU009 – Gestión de cursos (administrador)

| Identificador | HU009 |
|--------------|-------|
| **Título** | _Administrar cursos_ |
| **Descripción** | Como **administrador**, quiero crear, modificar, activar y desactivar cursos para controlar la oferta académica que se muestra a los estudiantes. |
| **Criterios de aceptación** | - Registro cursos con **código**, **nombre**, **créditos**, tipo (**regular/extensión**) y **costo** si extensión.<br>- Puedo editar datos del curso y configurar **grupo inicial y horario** desde el formulario.<br>- Puedo **activar/desactivar** cursos; los inactivos no permiten nuevas inscripciones.<br>- Reportes muestran **Total Inscripciones**. |
| **Mockup** | [[HU009]] |
| **Autor** | Julio Bolaños |

---

### HU010 – Gestión de profesores y grupos

| Identificador | HU010 |
|--------------|-------|
| **Título** | _Configurar profesores y grupos_ |
| **Descripción** | Como **administrador**, quiero registrar profesores y asignarlos a grupos de cursos para que las clases queden correctamente asociadas a un responsable. |
| **Criterios de aceptación** | - Se puede asignar **profesor** al grupo mediante el campo `profesorNombre`.<br>- Se crean **grupos** asociados al curso y periodo con **cupo máximo**.<br>- Se definen **horarios** por grupo (día, hora inicio/fin, salón). |
| **Mockup** | [[HU010]] |
| **Autor** | Julio Bolaños |

---

### HU011 – Configuración de horarios y cupos / consulta de inscripciones

| Identificador | HU011 |
|--------------|-------|
| **Título** | _Configurar horarios y cupos y consultar inscritos_ |
| **Descripción** | Como **administrador**, quiero configurar los horarios y cupos de los grupos y ver métricas de inscritos para controlar la oferta y ocupación de los cursos. |
| **Criterios de aceptación** | - Defino horarios para cada grupo (día, hora inicio, hora fin, salón).<br>- Establezco el **cupo máximo** por grupo.<br>- El sistema muestra **inscritosActuales/cupoMaximo** en la tarjeta del curso.<br>- En reportes se consulta **Total Inscripciones** global. |
| **Mockup** | [[HU010]] |
| **Autor** | Julio Bolaños |
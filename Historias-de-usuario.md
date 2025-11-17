# Historias de Usuario

---

### HU001 – Autenticación y roles

| Identificador | HU001 |
|--------------|-------|
| **Título** | _Autenticación y roles_ |
| **Descripción** | Como **estudiante o administrador**, quiero iniciar sesión con mis credenciales para acceder al sistema de forma segura. |
| **Criterios de aceptación** | - El sistema permite login con correo y contraseña.<br>- Solo usuarios registrados pueden acceder.<br>- Muestra mensaje de error si las credenciales son incorrectas.<br>- No es posible acceder a pantallas internas sin estar autenticado. |
| **Mockup** | [[HU001]] |
| **Autor** | Julio Bolaños |

---

### HU002 – Búsqueda de cursos

| Identificador | HU002 |
|--------------|-------|
| **Título** | _Búsqueda de cursos_ |
| **Descripción** | Como **estudiante**, quiero buscar cursos por nombre, código, programa y tipo (regular/extensión) para encontrar fácilmente las materias que puedo inscribir. |
| **Criterios de aceptación** | - El sistema permite buscar por texto (código o nombre del curso).<br>- El sistema permite filtrar por programa, tipo de curso y periodo académico.<br>- La búsqueda muestra al menos código, nombre y tipo de curso.<br>- Si no hay resultados, se muestra un mensaje indicando que no se encontraron cursos. |
| **Mockup** | [[HU002]] |
| **Autor** | Julio Bolaños |

---

### HU003 – Ver grupos, horarios y cupos

| Identificador | HU003 |
|--------------|-------|
| **Título** | _Consulta de grupos, horarios y cupos_ |
| **Descripción** | Como **estudiante**, quiero ver los grupos disponibles de un curso con sus horarios y cupos para escoger el que mejor se ajuste a mi agenda. |
| **Criterios de aceptación** | - Desde el detalle de un curso se listan sus grupos disponibles.<br>- Cada grupo muestra día(s) de la semana, hora de inicio, hora de fin y salón.<br>- Cada grupo muestra cupo máximo y cupo disponible.<br>- Si no hay grupos activos, el sistema lo indica claramente. |
| **Mockup** | [[HU003]] |
| **Autor** | Julio Bolaños |

---

### HU004 – Inscripción a cursos

| Identificador | HU004 |
|--------------|-------|
| **Título** | _Inscribirme en un curso_ |
| **Descripción** | Como **estudiante**, quiero inscribirme en un grupo con cupos disponibles para asegurar mi lugar en el curso. |
| **Criterios de aceptación** | - El estudiante puede seleccionar un grupo con cupos disponibles y confirmar la inscripción.<br>- El sistema valida que el grupo tenga cupo antes de registrar la inscripción.<br>- No se permiten inscripciones duplicadas al mismo grupo.<br>- Al inscribirme, el cupo disponible del grupo disminuye en 1. |
| **Mockup** | [[HU004]] |
| **Autor** | Julio Bolaños |

---

### HU005 – Ver mis inscripciones

| Identificador | HU005 |
|--------------|-------|
| **Título** | _Consulta de mis cursos inscritos_ |
| **Descripción** | Como **estudiante**, quiero ver un resumen de mis cursos inscritos con horarios y estado de la inscripción para confirmar mi carga académica. |
| **Criterios de aceptación** | - El sistema muestra la lista de cursos en los que estoy inscrito.<br>- Cada registro muestra curso, grupo, horario y estado de la inscripción (pendiente, confirmada, cancelada, etc.).<br>- El resumen es accesible desde el menú principal del estudiante.<br>- Si no tengo inscripciones, el sistema lo indica. |
| **Mockup** | [[HU005]] |
| **Autor** | Julio Bolaños |

---

### HU006 – Cancelación de inscripciones

| Identificador | HU006 |
|--------------|-------|
| **Título** | _Cancelar una inscripción_ |
| **Descripción** | Como **estudiante**, quiero cancelar la inscripción a un curso dentro del periodo permitido para ajustar mi horario si es necesario. |
| **Criterios de aceptación** | - Puedo ver mis cursos inscritos y elegir uno para cancelar.<br>- Solo se pueden cancelar inscripciones dentro del rango de fechas permitido.<br>- Al cancelar, el cupo disponible del grupo aumenta en 1.<br>- El historial conserva el registro de la inscripción cancelada. |
| **Mockup** | [[HU006]] |
| **Autor** | Julio Bolaños |

---

### HU007 – Pago de cursos de extensión

| Identificador | HU007 |
|--------------|-------|
| **Título** | _Pago en línea de curso de extensión_ |
| **Descripción** | Como **estudiante**, quiero pagar en línea los cursos de extensión para completar mi inscripción sin ir a la universidad. |
| **Criterios de aceptación** | - Para cursos marcados como extensión, al inscribirme se genera una orden de pago.<br>- El sistema redirige a la pasarela de pagos con el monto y referencia correctos.<br>- Si el pago es aprobado, el sistema registra el pago y la inscripción queda confirmada.<br>- Si el pago es rechazado o cancelado, la inscripción no se confirma y se notifica al estudiante. |
| **Mockup** | [[HU007]] |
| **Autor** | Julio Bolaños |

---

### HU008 – Confirmación por correo

| Identificador | HU008 |
|--------------|-------|
| **Título** | _Correo de confirmación_ |
| **Descripción** | Como **estudiante**, quiero recibir un correo de confirmación cuando me inscriba en un curso o se apruebe un pago, para tener un comprobante de la operación. |
| **Criterios de aceptación** | - Tras una inscripción exitosa, se envía un correo al email registrado del estudiante.<br>- El correo incluye curso, grupo, horario y estado de la inscripción.<br>- Para cursos de extensión, se envía un correo adicional con el resultado del pago.<br>- Si el envío falla, se registra el error para revisión. |
| **Mockup** | [[HU008]] |
| **Autor** | Julio Bolaños |

---

### HU009 – Gestión de cursos (administrador)

| Identificador | HU009 |
|--------------|-------|
| **Título** | _Administrar cursos_ |
| **Descripción** | Como **administrador**, quiero crear, modificar, activar y desactivar cursos para controlar la oferta académica que se muestra a los estudiantes. |
| **Criterios de aceptación** | - Puedo registrar cursos con código, nombre, descripción, créditos y tipo (regular/extensión).<br>- Puedo editar los datos de un curso existente según las políticas definidas.<br>- Puedo activar o desactivar cursos, afectando solo la oferta futura.<br>- Los cursos desactivados no aparecen para nuevas inscripciones. |
| **Mockup** | [[HU009]] |
| **Autor** | Julio Bolaños |

---

### HU010 – Gestión de profesores y grupos

| Identificador | HU010 |
|--------------|-------|
| **Título** | _Configurar profesores y grupos_ |
| **Descripción** | Como **administrador**, quiero registrar profesores y asignarlos a grupos de cursos para que las clases queden correctamente asociadas a un responsable. |
| **Criterios de aceptación** | - Puedo registrar profesores con sus datos básicos (nombre, identificación, correo, departamento, etc.).<br>- Puedo crear grupos asociados a un curso y a un periodo académico.<br>- Puedo asignar uno o más profesores a cada grupo.<br>- El profesor puede ver los grupos que dicta en su panel (si aplica). |
| **Mockup** | [[HU010]] |
| **Autor** | Julio Bolaños |

---

### HU011 – Configuración de horarios y cupos / consulta de inscripciones

| Identificador | HU011 |
|--------------|-------|
| **Título** | _Configurar horarios y cupos y consultar inscritos_ |
| **Descripción** | Como **administrador**, quiero configurar los horarios y cupos de los grupos y ver los estudiantes inscritos para controlar la oferta y ocupación de los cursos. |
| **Criterios de aceptación** | - Puedo definir horarios para cada grupo (día, hora de inicio, hora de fin, salón).<br>- Puedo establecer el cupo máximo de cada grupo.<br>- El sistema calcula y muestra el cupo disponible según las inscripciones activas.<br>- Puedo ver la lista de estudiantes inscritos en un grupo y el total de inscritos, cupo máximo y cupo disponible. |
| **Mockup** | [[HU011]] |
| **Autor** | Julio Bolaños |

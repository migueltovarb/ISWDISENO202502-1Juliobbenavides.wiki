# Levantamiento de Requerimientos  
_Plataforma de Inscripción a Cursos Universitarios_

---

## 1. Descripción general del sistema

La plataforma permite a los **estudiantes**:

- Consultar cursos ofrecidos por la universidad.
- Ver horarios y cupos disponibles por grupo.
- Inscribirse y cancelar inscripciones a cursos.
- Realizar pagos en línea para cursos de extensión.
- Recibir confirmaciones por correo electrónico.

Y permite a los **administradores**:

- Gestionar cursos (crear, modificar, activar/desactivar).
- Asignar profesores y configurar horarios.
- Gestionar cupos por grupo.
- Consultar inscripciones y pagos realizados.

El sistema se integra con:

- Una **pasarela de pagos** para los cursos de extensión.
- Un **servidor de correo** para notificaciones y confirmaciones.

---

## 2. Alcance

### 2.1 Incluye

- Gestión de usuarios (estudiante, profesor, administrador) y autenticación.
- Gestión de cursos, profesores, horarios y cupos.
- Inscripción y cancelación de cursos.
- Envío de correos de confirmación.
- Integración con pasarela de pagos para cursos de extensión.
- Reportes básicos de inscripciones (al menos un listado por curso/grupo).

### 2.2 Fuera de alcance (primera versión)

- Gestión completa de notas, calificaciones y actas.
- Integración profunda con el sistema académico central (más allá de lo necesario para el proyecto).
- Facturación electrónica legal ante entidades externas (DIAN, etc.) — se manejará solo un comprobante de pago interno.
- Módulos avanzados de analítica o BI.

---

## 3. Actores del sistema

| Actor         | Descripción                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Estudiante   | Usuario que consulta la oferta académica y se inscribe en cursos.          |
| Profesor     | Usuario que imparte uno o más grupos de cursos y consulta sus listas.      |
| Administrador| Usuario que gestiona cursos, grupos, horarios, cupos y reportes.           |
| Pasarela de pagos | Sistema externo que procesa pagos de cursos de extensión.             |
| Servidor de correo | Servicio externo que envía correos de confirmación y notificación.   |

---

## 4. Requerimientos funcionales

### 4.1 Lista de requerimientos funcionales

> Nota: Se marcan como **Esencial = Sí** los que son clave para el sistema.  
> Los demás se pueden dejar como **segunda versión** si tu profe te pide recortar.

| ID    | Nombre                      | Prioridad | Esencial |
|-------|-----------------------------|-----------|----------|
| RF-01 | Registro de estudiantes     | Media     | No       |
| RF-02 | Autenticación de usuarios   | Alta      | Sí       |
| RF-03 | Gestión de perfil           | Baja      | No       |
| RF-04 | Búsqueda de cursos          | Alta      | Sí       |
| RF-05 | Consulta de horarios        | Alta      | Sí       |
| RF-06 | Verificación de cupos       | Alta      | Sí       |
| RF-07 | Inscripción a cursos        | Alta      | Sí       |
| RF-08 | Gestión de prerrequisitos   | Media     | No       |
| RF-09 | Cancelación de inscripciones| Media     | Sí       |
| RF-10 | Confirmación por email      | Alta      | Sí       |
| RF-11 | Notificaciones de cambios   | Media     | No       |
| RF-12 | Creación de cursos          | Alta      | Sí       |
| RF-13 | Modificación de cursos      | Alta      | Sí       |
| RF-14 | Activación de cursos        | Alta      | Sí       |
| RF-15 | Desactivación de cursos     | Alta      | Sí       |
| RF-16 | Asignación de profesores    | Alta      | Sí       |
| RF-17 | Configuración de horarios   | Alta      | Sí       |
| RF-18 | Gestión de cupos            | Alta      | Sí       |
| RF-19 | Reportes de inscripciones   | Media     | No       |
| RF-20 | Integración de pagos        | Alta      | Sí       |
| RF-21 | Confirmación de pagos       | Alta      | Sí       |
| RF-22 | Facturación                 | Media     | No       |

> En la especificación detallada, RF-12 a RF-15 se agrupan como **“Gestión de cursos”** para simplificar.

---

### 4.2 Especificación detallada de requerimientos funcionales esenciales

#### RF-02 – Autenticación de usuarios

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-02 |
| **Nombre**             | Autenticación de usuarios |
| **Categoría**          | Funcional – Gestión de usuarios |
| **Descripción**        | El sistema debe permitir que estudiantes, profesores y administradores inicien sesión con sus credenciales para acceder a las funcionalidades de la plataforma según su rol. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - El sistema solicita usuario y contraseña.<br>- Si las credenciales son correctas, el usuario accede a su panel correspondiente (estudiante, profesor, administrador).<br>- Si las credenciales son incorrectas, se muestra un mensaje genérico sin revelar si el usuario existe.<br>- No es posible acceder a páginas internas sin estar autenticado. |

---

#### RF-04 – Búsqueda de cursos

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-04 |
| **Nombre**             | Búsqueda de cursos |
| **Categoría**          | Funcional – Gestión de oferta |
| **Descripción**        | El sistema debe permitir a los estudiantes buscar cursos disponibles por código, nombre, programa, tipo (regular/extensión) y periodo. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - El estudiante puede ingresar texto para buscar por código o nombre del curso.<br>- El estudiante puede aplicar filtros por programa, tipo y periodo.<br>- Si no hay resultados, se muestra un mensaje indicando que no se encontraron cursos.<br>- Los resultados muestran al menos código, nombre y si es curso de extensión. |

---

#### RF-05 – Consulta de horarios

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-05 |
| **Nombre**             | Consulta de horarios |
| **Categoría**          | Funcional – Gestión de oferta |
| **Descripción**        | El sistema debe mostrar los horarios detallados (días, horas y salones) de los grupos asociados a cada curso. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - Desde la vista de un curso, el estudiante puede ver los grupos disponibles y sus horarios.<br>- Cada grupo muestra día(s) de la semana, hora de inicio, hora de fin y salón.<br>- El horario se muestra antes de que el estudiante confirme la inscripción. |

---

#### RF-06 – Verificación de cupos

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-06 |
| **Nombre**             | Verificación de cupos |
| **Categoría**          | Funcional – Gestión de grupos |
| **Descripción**        | El sistema debe mostrar y actualizar el número de cupos disponibles para cada grupo y evitar que se inscriban más estudiantes de los permitidos. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - En la vista de grupos se muestra el cupo máximo y el cupo disponible.<br>- Si un grupo no tiene cupos disponibles, el sistema no permite nuevas inscripciones.<br>- Al inscribirse un estudiante, el cupo disponible disminuye en 1.<br>- Al cancelar una inscripción válida, el cupo disponible aumenta en 1. |

---

#### RF-07 – Inscripción a cursos

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-07 |
| **Nombre**             | Inscripción a cursos |
| **Categoría**          | Funcional – Gestión de inscripciones |
| **Descripción**        | El sistema debe permitir que los estudiantes se inscriban en grupos de cursos que tengan cupos disponibles y dentro del periodo de inscripción. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - El estudiante puede seleccionar un grupo con cupos disponibles y confirmar la inscripción.<br>- El sistema registra la inscripción asociada al estudiante y al grupo.<br>- No se permiten inscripciones duplicadas al mismo grupo para el mismo estudiante.<br>- Si el periodo de inscripción ha finalizado, el sistema bloquea nuevas inscripciones. |

---

#### RF-09 – Cancelación de inscripciones

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-09 |
| **Nombre**             | Cancelación de inscripciones |
| **Categoría**          | Funcional – Gestión de inscripciones |
| **Descripción**        | El sistema debe permitir que el estudiante cancele inscripciones activas dentro del periodo permitido, actualizando el estado y los cupos. |
| **Prioridad**          | Media |
| **Criterios de Aceptación** | - El estudiante puede ver la lista de cursos en los que está inscrito.<br>- El estudiante puede cancelar una inscripción siempre que esté en estado activo y dentro de las fechas permitidas.<br>- Al cancelar, el cupo disponible del grupo se incrementa en 1.<br>- El historial de inscripciones conserva el registro de la cancelación. |

---

#### RF-10 – Confirmación por email

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-10 |
| **Nombre**             | Confirmación por email |
| **Categoría**          | Funcional – Notificaciones |
| **Descripción**        | El sistema debe enviar un correo electrónico de confirmación al estudiante cuando se registre una inscripción exitosa y, en su caso, cuando se confirme el pago de un curso de extensión. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - Tras una inscripción exitosa, se envía un correo al email registrado del estudiante.<br>- El correo incluye al menos: nombre del curso, grupo, horario y estado de la inscripción.<br>- En caso de cursos de extensión, se envía un correo adicional al confirmarse el pago.<br>- Si el envío de correo falla, el sistema registra el evento para revisión. |

---

#### RF-12 (agrupa RF-12 a RF-15) – Gestión de cursos

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-12 |
| **Nombre**             | Gestión de cursos |
| **Categoría**          | Funcional – Administración |
| **Descripción**        | El sistema debe permitir a los administradores crear, modificar, activar y desactivar cursos, incluyendo la indicación de si son regulares o de extensión. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - El administrador puede crear cursos con código, nombre, descripción, créditos y tipo (regular/extensión).<br>- El administrador puede modificar los datos de un curso existente (excepto el identificador, según políticas).<br>- El administrador puede activar o desactivar un curso para definir si se puede ofertar en nuevos periodos.<br>- Los cursos desactivados no pueden ser asociados a nuevos grupos. |

---

#### RF-16 – Asignación de profesores

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-16 |
| **Nombre**             | Asignación de profesores |
| **Categoría**          | Funcional – Administración |
| **Descripción**        | El sistema debe permitir a los administradores asignar uno o más profesores a los grupos de los cursos ofrecidos. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - El administrador puede seleccionar un grupo y asociarlo a un profesor registrado.<br>- Un grupo debe tener al menos un profesor asignado para ser ofertado.<br>- El profesor puede ver la lista de grupos que dicta en su panel. |

---

#### RF-17 – Configuración de horarios

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-17 |
| **Nombre**             | Configuración de horarios |
| **Categoría**          | Funcional – Administración |
| **Descripción**        | El sistema debe permitir configurar los horarios (día, hora y salón) de cada grupo de curso. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - El administrador puede registrar uno o varios tramos de horario para cada grupo.<br>- Cada tramo incluye día de la semana, hora de inicio, hora de fin y salón.<br>- El sistema valida que la hora de fin sea posterior a la hora de inicio.<br>- Los horarios configurados se muestran a estudiantes y profesores. |

---

#### RF-18 – Gestión de cupos

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-18 |
| **Nombre**             | Gestión de cupos |
| **Categoría**          | Funcional – Administración |
| **Descripción**        | El sistema debe permitir definir el cupo máximo de cada grupo y debe calcular el cupo disponible en función de las inscripciones activas. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - El administrador puede establecer el cupo máximo para cada grupo.<br>- El cupo disponible se calcula automáticamente como cupo máximo menos inscripciones activas.<br>- No se permite establecer un cupo máximo menor al número de estudiantes ya inscritos sin una acción explícita (por ejemplo, mostrar advertencia). |

---

#### RF-20 – Integración de pagos

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-20 |
| **Nombre**             | Integración de pagos |
| **Categoría**          | Funcional – Pagos (curso de extensión) |
| **Descripción**        | El sistema debe integrarse con una pasarela de pagos para procesar los pagos de cursos de extensión, enviando el monto y la referencia de la orden. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - Para cursos de extensión, al confirmar la inscripción se redirige al estudiante a la pasarela de pagos.<br>- El sistema envía a la pasarela el monto, la referencia de la orden y los datos básicos requeridos.<br>- La pasarela devuelve un estado de la transacción (aprobada, rechazada, pendiente). |

---

#### RF-21 – Confirmación de pagos

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RF-21 |
| **Nombre**             | Confirmación de pagos |
| **Categoría**          | Funcional – Pagos (curso de extensión) |
| **Descripción**        | El sistema debe registrar el resultado de los pagos de cursos de extensión y asociarlo a la inscripción correspondiente, solo confirmando la inscripción cuando el pago sea aprobado. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - Al recibir la respuesta de la pasarela, el sistema actualiza el estado del pago (aprobado, rechazado, pendiente).<br>- Solo si el pago está aprobado, la inscripción del estudiante pasa a estado confirmada.<br>- Si el pago es rechazado o cancelado, la inscripción se marca como no confirmada y se notifica al estudiante. |

---

## 5. Requerimientos no funcionales

### 5.1 Lista de requerimientos no funcionales

| ID     | Nombre                         | Categoría          | Prioridad | Esencial |
|--------|--------------------------------|--------------------|-----------|----------|
| RNF-01 | Tiempo de respuesta            | Rendimiento        | Alta      | Sí       |
| RNF-02 | Concurrencia                   | Rendimiento        | Media     | Sí       |
| RNF-03 | Escalabilidad                  | Rendimiento        | Media     | No       |
| RNF-04 | Cifrado de datos               | Seguridad          | Alta      | Sí       |
| RNF-05 | Protección de datos personales | Seguridad          | Alta      | Sí       |
| RNF-06 | Autenticación segura           | Seguridad          | Alta      | Sí       |
| RNF-07 | Disponibilidad del sistema     | Disponibilidad     | Alta      | Sí       |
| RNF-08 | Respaldos                      | Confiabilidad      | Media     | No       |
| RNF-09 | Interfaz intuitiva             | Usabilidad         | Media     | Sí       |
| RNF-10 | Accesibilidad                  | Usabilidad         | Media     | No       |
| RNF-11 | Compatibilidad                 | Usabilidad/Técnico | Media     | No       |
| RNF-12 | Responsividad                  | Usabilidad         | Media     | Sí       |
| RNF-13 | Documentación                  | Proceso            | Media     | No       |
| RNF-14 | Modularidad                    | Diseño interno     | Media     | No       |
| RNF-15 | Logs del sistema               | Mantenibilidad     | Media     | No       |

---

### 5.2 Especificación detallada de requerimientos no funcionales esenciales

#### RNF-01 – Tiempo de respuesta

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RNF-01 |
| **Nombre**             | Tiempo de respuesta |
| **Categoría**          | Rendimiento |
| **Descripción**        | El sistema debe responder a consultas de usuarios en un tiempo adecuado bajo condiciones normales de operación, incluyendo búsquedas, consultas de horarios y operaciones de inscripción. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - 95% de las consultas responden en ≤ 3 segundos.<br>- Búsquedas complejas no exceden los 5 segundos.<br>- Operaciones críticas (inscripción/pago) responden en ≤ 2 segundos desde la acción del usuario.<br>- El tiempo de carga inicial de la página principal es ≤ 4 segundos. |

---

#### RNF-02 – Concurrencia

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RNF-02 |
| **Nombre**             | Concurrencia |
| **Categoría**          | Rendimiento |
| **Descripción**        | El sistema debe soportar múltiples usuarios accediendo y realizando operaciones de forma simultánea sin degradación severa del rendimiento ni inconsistencias en los datos. |
| **Prioridad**          | Media |
| **Criterios de Aceptación** | - El sistema soporta al menos N usuarios concurrentes (definir con el docente) manteniendo los tiempos de respuesta de RNF-01.<br>- No se producen inscripciones duplicadas al mismo cupo cuando varios usuarios intentan inscribirse al mismo grupo al mismo tiempo.<br>- No se registran errores de concurrencia (deadlocks visibles para el usuario). |

---

#### RNF-04 – Cifrado de datos

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RNF-04 |
| **Nombre**             | Cifrado de datos |
| **Categoría**          | Seguridad |
| **Descripción**        | Toda comunicación entre cliente y servidor debe estar cifrada, y las contraseñas deben almacenarse de forma segura. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - El acceso a la aplicación se realiza mediante HTTPS.<br>- Las contraseñas se almacenan usando hash seguro (ej. bcrypt, Argon2 o similar).<br>- No se transmiten contraseñas en texto plano. |

---

#### RNF-05 – Protección de datos personales

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RNF-05 |
| **Nombre**             | Protección de datos personales |
| **Categoría**          | Seguridad |
| **Descripción**        | El sistema debe proteger los datos personales de los usuarios y limitar su acceso según el rol. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - Solo los administradores autorizados pueden ver información sensible de los estudiantes (no se muestran contraseñas, ni información no necesaria).<br>- El estudiante solo puede ver y editar su propia información de perfil.<br>- No se exponen datos personales en URLs ni en mensajes de error. |

---

#### RNF-06 – Autenticación segura

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RNF-06 |
| **Nombre**             | Autenticación segura |
| **Categoría**          | Seguridad |
| **Descripción**        | El proceso de autenticación debe aplicar buenas prácticas de seguridad para reducir riesgos de acceso no autorizado. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - Las contraseñas cumplen una política mínima (longitud, complejidad) definida.<br>- Tras varios intentos fallidos consecutivos, la cuenta se bloquea temporalmente o se aplica un mecanismo de protección.<br>- Las sesiones se cierran tras un tiempo configurable de inactividad. |

---

#### RNF-07 – Disponibilidad del sistema

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RNF-07 |
| **Nombre**             | Disponibilidad del sistema |
| **Categoría**          | Disponibilidad |
| **Descripción**        | El sistema debe estar disponible para los usuarios durante la mayor parte del periodo académico, especialmente en épocas de inscripción. |
| **Prioridad**          | Alta |
| **Criterios de Aceptación** | - El sistema alcanza al menos un 99% de disponibilidad durante el periodo de inscripción definido.<br>- Las ventanas de mantenimiento se realizan fuera de los horarios críticos de inscripción y se comunican previamente. |

---

#### RNF-09 – Interfaz intuitiva

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RNF-09 |
| **Nombre**             | Interfaz intuitiva |
| **Categoría**          | Usabilidad |
| **Descripción**        | La interfaz debe ser clara y fácil de usar para que los usuarios realicen sus tareas principales con el mínimo de pasos posible. |
| **Prioridad**          | Media |
| **Criterios de Aceptación** | - Las acciones principales (buscar curso, inscribirse, ver inscripciones) se realizan en un máximo de 3 clics desde la pantalla inicial tras el login.<br>- Los botones y enlaces tienen etiquetas claras y coherentes.<br>- No se requiere conocimiento técnico avanzado para usar la plataforma. |

---

#### RNF-12 – Responsividad

| Atributo               | Descripción |
|------------------------|------------|
| **Identificador**      | RNF-12 |
| **Nombre**             | Responsividad |
| **Categoría**          | Usabilidad |
| **Descripción**        | La interfaz debe adaptarse correctamente a diferentes tamaños de pantalla (escritorio, tablet, móvil). |
| **Prioridad**          | Media |
| **Criterios de Aceptación** | - Las pantallas principales son usables en resoluciones de escritorio y móviles sin necesidad de hacer zoom excesivo.<br>- Los elementos de la interfaz se reacomodan para evitar barras de desplazamiento horizontales en pantallas móviles modernas. |


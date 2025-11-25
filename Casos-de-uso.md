# CASOS DE USO 
PLATAFORMA DE INSCRIPCIONES UNIVERSITARIAS  
Versión: 1.0  
Fecha: 23 de noviembre de 2025  
Estado: Aprobado

Este documento describe los casos de uso para el sistema de Inscripción de Cursos, detallando las interacciones entre los actores (**Estudiante** y **Administrador**) y el sistema.

## Casos de Uso Fundamentales
- UC-001 Autenticar Usuario
- UC-002 Registrar Usuario
- UC-003 Buscar y Consultar Curso (grupos/horarios/cupos)
- UC-004 Inscribir en Curso (Estudiante)
- UC-005 Pago de Curso de Extensión (Estudiante)
- UC-006 Cancelar Inscripción (Estudiante)
- UC-007 Gestión de Cursos (Administrador)
- UC-008 Configurar Grupos y Horarios (Administrador)
- UC-009 Reportes de Inscripciones (Administrador)
- UC-010 Notificaciones (Inscripción y Pago)
- UC-011 Persistencia de Sesión (JWT Cookie)

---

## CASO DE USO: Autenticar Usuario
Campo | Descripción
----- | -----------
ID | UC-001
Nombre | Autenticar Usuario
Actores | Estudiante, Administrador
Descripción | Permite el ingreso seguro al sistema mediante credenciales válidas.
Precondiciones | Usuario registrado; conexión a internet; API disponible.
Postcondiciones | Usuario autenticado con sesión activa (cookie `SESSION`); acceso al dashboard por rol.

### Flujo Principal
1. El usuario accede a la página de login.
2. El sistema muestra el formulario de autenticación.
3. El usuario ingresa correo, identificación y contraseña.
4. El sistema valida formato y campos requeridos.
5. El sistema verifica credenciales en la base de datos.
6. El sistema genera JWT y envía cookie `SESSION` (HttpOnly).
7. El sistema redirige al panel correspondiente según rol.
8. El usuario ingresa al dashboard.

### Flujos Alternativos
- 4a. Formato inválido: Mostrar error; volver al paso 3.
- 5a. Credenciales incorrectas: Mostrar “Credenciales inválidas”; volver al paso 3.
- 6a. Cuenta inexistente/inactiva: Mostrar mensaje y ofrecer contactar soporte.

---

## CASO DE USO: Registrar Usuario
Campo | Descripción
----- | -----------
ID | UC-002
Nombre | Registrar Usuario
Actores | Estudiante
Descripción | Permite crear una cuenta con datos personales y programa/semestre.
Precondiciones | El usuario no debe estar registrado.
Postcondiciones | Cuenta creada; sesión opcionalmente iniciada; datos persistidos en MongoDB.

### Flujo Principal
1. El usuario accede a la página de registro.
2. Ingresa nombre, apellido, identificación, correo, contraseña y confirma contraseña.
3. Selecciona rol (Estudiante/Admin) y programa/semestre.
4. El sistema valida formato y unicidad de correo/identificación.
5. El sistema crea el usuario (password hasheada con BCrypt).
6. El sistema devuelve el usuario creado y permite login inmediato.

### Flujos Alternativos
- 3a. Datos incompletos/invalidos: Mostrar mensaje; volver al paso 2.
- 4a. Correo/identificación existentes: Mostrar “Ya registrado”.

---

## CASO DE USO: Buscar y Consultar Curso
Campo | Descripción
----- | -----------
ID | UC-003
Nombre | Buscar y Consultar Curso
Actores | Estudiante
Descripción | Permite consultar el catálogo y ver grupos/horarios/cupos.
Precondiciones | Estudiante autenticado.
Postcondiciones | Detalle visible del curso y grupos disponibles.

### Flujo Principal
1. El estudiante abre la sección **Cursos**.
2. El sistema muestra listado filtrable por texto, programa, tipo (regular/extensión) y periodo.
3. El estudiante selecciona un curso.
4. El sistema muestra grupos con profesor, horario, cupo y estado del curso (activo/inactivo).

### Flujos Alternativos
- 2a. Sin resultados: Mostrar mensaje “No se encontraron cursos”.
- 4a. Curso inactivo: Mostrar estado y deshabilitar “Inscribir”.

---

## CASO DE USO: Inscribir en Curso
Campo | Descripción
----- | -----------
ID | UC-004
Nombre | Inscribir en Curso
Actores | Estudiante
Descripción | Permite inscribirse en un grupo con cupo disponible.
Precondiciones | Estudiante autenticado; curso activo; ventana de inscripción vigente.
Postcondiciones | Inscripción registrada; cupo actualizado.

### Flujo Principal
1. El estudiante elige grupo y confirma inscripción.
2. El sistema valida cupo disponible y estado del curso.
3. El sistema registra la inscripción y aumenta `inscritosActuales` con operación atómica.
4. Si el curso es **regular**, estado = **ACTIVA** y se muestra en “Mis Inscripciones”.
5. Si el curso es **extensión**, estado = **PENDIENTE_PAGO** y se muestra en “Pagos”.
6. El sistema guarda notificación correspondiente.

### Flujos Alternativos
- 2a. Grupo lleno: Mostrar “Cupo lleno”.
- 2b. Inscripción duplicada: Mostrar “Ya estás inscrito en este grupo”.

---

## CASO DE USO: Pago de Curso de Extensión
Campo | Descripción
----- | -----------
ID | UC-005
Nombre | Pago de Curso de Extensión
Actores | Estudiante
Descripción | Completa el pago para confirmar una inscripción pendiente.
Precondiciones | Inscripción con estado **PENDIENTE_PAGO**.
Postcondiciones | Pago registrado; inscripción pasa a **ACTIVA**; notificación de pago.

### Flujo Principal
1. El estudiante abre **Pagos** y selecciona “Pagar ahora”.
2. El sistema genera referencia y registra pago.
3. El sistema marca pago **APROBADA** y cambia inscripción a **ACTIVA**.
4. El sistema envía notificación “Confirmación de pago”.
5. La UI actualiza “Mis Inscripciones” y “Notificaciones”.

### Flujos Alternativos
- 3a. Pago **RECHAZADA/CANCELADA**: Mantener estado **NO_CONFIRMADA**; notificar.

---

## CASO DE USO: Cancelar Inscripción
Campo | Descripción
----- | -----------
ID | UC-006
Nombre | Cancelar Inscripción
Actores | Estudiante
Descripción | Permite cancelar dentro del periodo permitido.
Precondiciones | Inscripción existente; ventana de cancelación permitida.
Postcondiciones | Inscripción **CANCELADA**; cupo del grupo se libera.

### Flujo Principal
1. El estudiante abre **Mis Inscripciones**.
2. Selecciona “Cancelar” en una inscripción.
3. El sistema valida fechas y estado.
4. El sistema persiste **CANCELADA** y decrementa `inscritosActuales`.
5. Notifica la operación.

---

## CASO DE USO: Gestión de Cursos
Campo | Descripción
----- | -----------
ID | UC-007
Nombre | Gestión de Cursos
Actores | Administrador
Descripción | Crear, editar, activar y desactivar cursos.
Precondiciones | Administrador autenticado.
Postcondiciones | Oferta académica actualizada.

### Flujo Principal
1. El administrador abre **Gestión de Cursos**.
2. Selecciona “Crear nuevo curso”.
3. Ingresa código, nombre, programa, periodo, créditos, tipo y costo.
4. Configura grupo inicial (código, profesor, cupo) y horario.
5. El sistema valida y guarda (grupo/horario por defecto si faltan).
6. Puede editar curso existente o **activar/desactivar**.
7. Al desactivar, el curso no permite nuevas inscripciones.

### Flujos Alternativos
- 3a. Datos incompletos: Mostrar error; volver al paso 3.
- 6a. Desactivar curso con inscripciones activas: mantener historial; impedir nuevas inscripciones.

---

## CASO DE USO: Configurar Grupos y Horarios
Campo | Descripción
----- | -----------
ID | UC-008
Nombre | Configurar Grupos y Horarios
Actores | Administrador
Descripción | Define profesores, cupos y horarios por grupo.
Precondiciones | Curso creado.
Postcondiciones | Grupos listos para inscripción.

### Flujo Principal
1. El administrador abre la edición del curso.
2. Asigna `profesorNombre` al grupo.
3. Define `cupoMaximo`.
4. Configura horarios (día, hora inicio/fin, salón).
5. Guarda cambios.

---

## CASO DE USO: Reportes de Inscripciones
Campo | Descripción
----- | -----------
ID | UC-009
Nombre | Reportes de Inscripciones
Actores | Administrador
Descripción | Consultar métricas globales.
Precondiciones | Administrador autenticado.
Postcondiciones | Métrica **Total Inscripciones** mostrada.

### Flujo Principal
1. El administrador abre **Reportes**.
2. El sistema consulta `/api/inscripciones/count`.
3. Muestra **Total Inscripciones**.

---

## CASO DE USO: Notificaciones
Campo | Descripción
----- | -----------
ID | UC-010
Nombre | Notificaciones de Inscripción y Pago
Actores | Estudiante
Descripción | Recibir notificaciones por inscripción confirmada, pago pendiente y pago aprobado.
Precondiciones | Inscripción/Pago realizados.
Postcondiciones | Notificaciones persistidas y visibles en la UI.

### Flujo Principal
1. Tras inscribir, el sistema guarda notificación:
   - Regular: “Inscripción confirmada (ACTIVA)”.
   - Extensión: “Pago pendiente de inscripción (PENDIENTE_PAGO)”.
2. Tras pagar, el sistema guarda “Confirmación de pago (APROBADA)”.
3. La UI muestra badges: **Confirmada** (verde), **Pendiente de pago** (amarillo), **Pago aprobado** (verde).

---

## CASO DE USO: Persistencia de Sesión
Campo | Descripción
----- | -----------
ID | UC-011
Nombre | Persistencia de Sesión
Actores | Estudiante, Administrador
Descripción | Mantener sesión entre recargas mediante cookie `SESSION` con JWT.
Precondiciones | Login previo exitoso.
Postcondiciones | Rehidratación de usuario en la carga inicial.

### Flujo Principal
1. El usuario recarga la página.
2. La UI llama `GET /api/auth/me` con credenciales incluidas.
3. El backend valida cookie `SESSION` y devuelve el **Usuario**.
4. La UI rehidrata el estado y muestra el dashboard correspondiente.

---
# Escenarios de Calidad

---

## EC-01 – Control de acceso sin autenticación

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-01 |
| **Atributo de Calidad** | Seguridad (RNF-05, RNF-06) |
| **Escenario** | Un usuario intenta acceder al módulo de inscripción o administración sin haber iniciado sesión. |
| **Estímulo** | El usuario intenta acceder a cualquier URL interna del sistema (por ejemplo, “Mis inscripciones” o “Gestión de cursos”) sin sesión activa. |
| **Fuente del Estímulo** | Usuario no autenticado o con sesión expirada. |
| **Entorno** | Sistema funcionando normalmente, periodo de uso regular. |
| **Artefacto** | Módulo de autenticación/autorización y middleware de seguridad. |
| **Respuesta** | El sistema bloquea el acceso, redirige a la pantalla de login y registra el intento en el historial. |
| **Medida de Respuesta** | - El usuario no puede ver ni ejecutar ninguna funcionalidad interna sin autenticarse.<br>- Se muestra un mensaje claro: “Debe iniciar sesión para continuar”.<br>- La redirección a la página de login ocurre en ≤ 2 segundos.<br>- El intento se registra con fecha, hora y URL solicitada. |

---

## EC-02 – Rendimiento en búsqueda de cursos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-02 |
| **Atributo de Calidad** | Rendimiento (RNF-01) |
| **Escenario** | Un estudiante realiza una búsqueda de cursos aplicando varios filtros (programa, tipo, periodo) durante horas pico. |
| **Estímulo** | Petición de búsqueda desde la interfaz de “Buscar cursos”. |
| **Fuente del Estímulo** | Estudiante autenticado. |
| **Entorno** | Sistema en periodo de inscripción, con carga moderada/alta y base de datos con muchos cursos y grupos. |
| **Artefacto** | Servicio de búsqueda de cursos, capa de acceso a datos y base de datos. |
| **Respuesta** | El sistema retorna la lista de cursos que cumplen los filtros o un mensaje indicando que no hay resultados, sin errores. |
| **Medida de Respuesta** | - El 95% de las búsquedas responde en ≤ 3 segundos.<br>- Búsquedas con varios filtros no exceden los 5 segundos.<br>- No se generan errores de tiempo de espera (timeout) en condiciones normales.<br>- El usuario puede realizar búsquedas consecutivas sin notar degradación severa. |

---

## EC-03 – Concurrencia en inscripción a un mismo grupo

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-03 |
| **Atributo de Calidad** | Rendimiento / Concurrencia (RNF-02, RNF-01) |
| **Escenario** | Varios estudiantes intentan inscribirse simultáneamente en el mismo grupo que tiene pocos cupos disponibles. |
| **Estímulo** | Múltiples solicitudes de inscripción al mismo grupo en un intervalo de tiempo muy corto. |
| **Fuente del Estímulo** | Estudiantes autenticados durante el inicio del periodo de inscripción. |
| **Entorno** | Sistema en alta demanda, con muchos usuarios concurrentes. |
| **Artefacto** | Servicio de gestión de inscripciones, lógica de negocio de cupos y base de datos. |
| **Respuesta** | El sistema registra solo hasta el número máximo de cupos permitidos, rechaza inscripciones adicionales y responde a todos los estudiantes sin bloquearse. |
| **Medida de Respuesta** | - No se excede el cupo máximo del grupo (no hay sobre-inscripción).<br>- Las solicitudes exitosas cambian el cupo disponible de forma consistente.<br>- Las inscripciones rechazadas muestran mensaje claro: “Cupo lleno”.<br>- El tiempo de respuesta por solicitud es ≤ 2 segundos para el 95% de los casos. |

---

## EC-04 – Disponibilidad durante el periodo de inscripción

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-04 |
| **Atributo de Calidad** | Disponibilidad (RNF-07) |
| **Escenario** | Durante el periodo oficial de inscripción, se presenta una falla temporal en el servidor de la aplicación. |
| **Estímulo** | Caída del servicio de aplicación o reinicio del servidor. |
| **Fuente del Estímulo** | Falla de infraestructura, actualización o error inesperado. |
| **Entorno** | Periodo de inscripción activo, con estudiantes intentando usar el sistema. |
| **Artefacto** | Servidor de aplicación, configuración de despliegue y (si aplica) balanceador de carga. |
| **Respuesta** | El sistema se recupera y vuelve a estar disponible sin pérdida de inscripciones confirmadas y mostrando mensajes adecuados mientras está fuera de servicio. |
| **Medida de Respuesta** | - El tiempo máximo de indisponibilidad durante el periodo de inscripción no supera el valor acordado (por ejemplo, 15 minutos continuos).<br>- Las inscripciones confirmadas antes de la falla permanecen registradas correctamente.<br>- Mientras el sistema está caído, los usuarios ven un mensaje de mantenimiento o error controlado, no errores técnicos crudos.<br>- El sistema alcanza al menos 99% de disponibilidad durante la ventana oficial de inscripción. |

---

## EC-05 – Usabilidad y responsividad en inscripción desde móvil

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-05 |
| **Atributo de Calidad** | Usabilidad / Responsividad (RNF-09, RNF-12) |
| **Escenario** | Un estudiante que usa el sistema por primera vez intenta inscribirse en un curso desde su teléfono móvil. |
| **Estímulo** | Navegación a través de las pantallas de búsqueda, detalle de curso y confirmación de inscripción desde un navegador móvil. |
| **Fuente del Estímulo** | Estudiante autenticado, sin capacitación previa, usando un dispositivo con pantalla pequeña. |
| **Entorno** | Sistema funcionando normalmente, acceso desde navegador móvil estándar. |
| **Artefacto** | Interfaz web (frontend), diseño responsivo y flujo de inscripción. |
| **Respuesta** | El estudiante puede completar el proceso de inscripción sin dificultades, con una interfaz que se adapta al tamaño de la pantalla. |
| **Medida de Respuesta** | - El estudiante puede completar una inscripción en ≤ 5 pasos desde la pantalla inicial tras el login.<br>- No aparecen barras de desplazamiento horizontales innecesarias en vistas móviles principales.<br>- Todos los botones y campos son accesibles y legibles en pantallas pequeñas.<br>- Durante una prueba con usuarios, al menos el 80% logra inscribirse sin ayuda adicional. |

---

## EC-06 – Cifrado de comunicación

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-06 |
| **Atributo de Calidad** | Seguridad – Cifrado de datos (RNF-04) |
| **Escenario** | Un estudiante se conecta al sistema desde una red Wi-Fi pública para iniciar sesión y consultar sus cursos. |
| **Estímulo** | El usuario ingresa su URL del sistema y sus credenciales desde un navegador. |
| **Fuente del Estímulo** | Estudiante autenticado o en proceso de autenticarse. |
| **Entorno** | Red potencialmente insegura (Wi-Fi pública), sistema en operación normal. |
| **Artefacto** | Servidor web, configuración HTTPS, manejo de sesiones. |
| **Respuesta** | Toda la comunicación entre el navegador y el servidor se realiza cifrada y las credenciales nunca viajan en texto plano. |
| **Medida de Respuesta** | - El sistema fuerza el uso de HTTPS (las peticiones HTTP son redirigidas automáticamente a HTTPS).<br>- Los certificados son válidos y no expirados.<br>- No se transmiten credenciales ni tokens en texto plano en ninguna petición o respuesta.<br>- Herramientas de inspección de tráfico (sniffer) no pueden leer usuario/contraseña ni datos sensibles. |

---

## EC-07 – Copias de seguridad y recuperación

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-07 |
| **Atributo de Calidad** | Confiabilidad – Respaldos (RNF-08) |
| **Escenario** | Se produce un error en la base de datos que corrompe los registros de inscripciones de un día. |
| **Estímulo** | Falla lógica o técnica que genera pérdida o corrupción de datos recientes. |
| **Fuente del Estímulo** | Error de sistema, fallo de hardware o operación administrativa incorrecta. |
| **Entorno** | Sistema en operación; se detecta el problema después de un periodo corto de tiempo. |
| **Artefacto** | Mecanismo de backup de base de datos y procedimiento de restauración. |
| **Respuesta** | El sistema permite restaurar la información afectada a partir de la copia de seguridad más reciente disponible. |
| **Medida de Respuesta** | - Se realizan respaldos automáticos al menos una vez al día (definir frecuencia exacta).<br>- La restauración desde el último backup completo se puede realizar en un tiempo máximo acordado (por ejemplo, ≤ 2 horas).<br>- La pérdida máxima de datos (RPO) no supera el intervalo entre respaldos (por ejemplo, 24 horas).<br>- Después de la restauración, las inscripciones previas a la falla se mantienen consistentes. |

---

## EC-08 – Accesibilidad básica

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-08 |
| **Atributo de Calidad** | Usabilidad – Accesibilidad (RNF-10) |
| **Escenario** | Un usuario con baja visión utiliza un lector de pantalla para navegar por la plataforma e inscribirse en un curso. |
| **Estímulo** | Navegación mediante teclado y lector de pantalla por las pantallas principales (login, búsqueda de cursos, inscripciones). |
| **Fuente del Estímulo** | Estudiante con discapacidad visual. |
| **Entorno** | Sistema funcionando normalmente, navegador de escritorio con lector de pantalla activo. |
| **Artefacto** | Interfaz web (HTML, etiquetas, roles ARIA, estructura de la página). |
| **Respuesta** | El usuario puede comprender la información y completar el flujo de inscripción utilizando únicamente el teclado y su lector de pantalla. |
| **Medida de Respuesta** | - Todos los campos de formularios tienen etiquetas asociadas y textos descriptivos.<br>- Los elementos interactivos son accesibles mediante tabulación en un orden lógico.<br>- Las imágenes relevantes tienen texto alternativo.<br>- En pruebas básicas de accesibilidad, el usuario logra completar una inscripción sin ayuda visual. |

---

## EC-09 – Compatibilidad entre navegadores

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-09 |
| **Atributo de Calidad** | Compatibilidad (RNF-11) |
| **Escenario** | Diferentes usuarios acceden al sistema desde navegadores distintos (Chrome, Firefox, Edge) para realizar operaciones comunes. |
| **Estímulo** | Acceso y uso de las funciones principales (login, búsqueda, inscripción) desde diferentes navegadores actualizados. |
| **Fuente del Estímulo** | Estudiantes y administradores con distintos navegadores y sistemas operativos. |
| **Entorno** | Sistema en producción, navegadores en versiones soportadas. |
| **Artefacto** | Frontend web (HTML, CSS, JS) y configuración del servidor. |
| **Respuesta** | El sistema se visualiza correctamente y todas las funcionalidades principales operan sin errores críticos en los navegadores soportados. |
| **Medida de Respuesta** | - Las pantallas principales se ven sin desbordes ni elementos desalineados en navegadores soportados.<br>- No se presentan errores de JavaScript que impidan completar acciones clave.<br>- Los tiempos de respuesta son similares (dentro de un rango razonable) entre navegadores.<br>- Las pruebas de aceptación se ejecutan en al menos los 3 navegadores definidos como soporte mínimo. |

---

## EC-10 – Trazabilidad y logs de operaciones

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-10 |
| **Atributo de Calidad** | Mantenibilidad – Logs del sistema (RNF-15) |
| **Escenario** | Un administrador necesita investigar un problema reportado por un estudiante que indica que “no se registró” una inscripción o un pago. |
| **Estímulo** | Solicitud de revisión de un incidente específico (día, hora aproximada, usuario, curso). |
| **Fuente del Estímulo** | Estudiante o mesa de ayuda reportando el incidente. |
| **Entorno** | Sistema en producción, con logs habilitados. |
| **Artefacto** | Módulo de logging de la aplicación y almacenamiento de registros. |
| **Respuesta** | El administrador o equipo técnico puede rastrear las acciones realizadas por el usuario y determinar qué ocurrió (éxito, fallo, error de pago, etc.). |
| **Medida de Respuesta** | - Por cada operación crítica (login, inscripción, pago) se registra: usuario, fecha/hora, acción, resultado y mensajes de error si los hay.<br>- Los logs se conservan al menos durante el periodo académico vigente.<br>- La información registrada es suficiente para reconstruir el flujo principal del incidente.<br>- El acceso a los logs está restringido a personal autorizado. |


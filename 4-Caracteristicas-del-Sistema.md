# 4. Características del Sistema (Requerimientos Funcionales)

Esta sección describe las características funcionales del sistema, organizadas por áreas de funcionalidad. Cada característica incluye una descripción detallada, su prioridad, y los requerimientos específicos que la componen. Las historias de usuario completas, criterios de aceptación y wireframes correspondientes se encuentran documentados en los Issues de GitHub vinculados en cada sección.

---

## 4.1. Registro de Reclamos

### 4.1.1. Descripción y Prioridad

El sistema debe permitir a los usuarios registrar nuevos reclamos proporcionando información básica sobre su identidad y el problema que desean reportar. Esta es una funcionalidad central del sistema, ya que constituye el punto de entrada de todos los casos.

**Prioridad:** Alta

### 4.1.2. Secuencias de Estímulo/Respuesta

1. El usuario accede a la pantalla de registro de reclamo
2. El sistema muestra un formulario con los campos requeridos (nombre, documento, correo, descripción, categoría)
3. El usuario completa los campos del formulario
4. El usuario selecciona una categoría del menú desplegable (Técnico, Administrativo, Servicio)
5. El usuario opcionalmente adjunta evidencias (documentos o imágenes)
6. El usuario envía el formulario
7. El sistema valida que todos los campos obligatorios estén completos y correctos
8. El sistema genera un número único de reclamo
9. El sistema almacena el reclamo en la base de datos con estado "Pendiente de Validación"
10. El sistema muestra una pantalla de confirmación con el número de reclamo
11. El sistema envía un correo electrónico de confirmación al usuario


### Diagrama de Flujo del Proceso

El siguiente diagrama ilustra visualmente el flujo completo del proceso de registro y gestión de reclamos:

<img width="300" height="1584" alt="diagrama_flujo_reclamo" src="https://github.com/user-attachments/assets/131b588d-6782-486e-8d00-82d7841c686d" />


### 4.1.3. Requerimientos Funcionales

**REQ-1:** El sistema debe validar que el campo de correo electrónico tenga un formato válido (contiene @ y dominio).

**REQ-2:** El sistema debe permitir adjuntar hasta 3 archivos como evidencia.

**REQ-3:** Los archivos adjuntos deben estar en formato PDF, JPG o PNG únicamente.

**REQ-4:** Cada archivo adjunto no debe exceder los 5 MB de tamaño.

**REQ-5:** El sistema debe generar un número único de reclamo con el formato `REC-AAAA-NNNNN` (donde AAAA es el año y NNNNN es un número secuencial de 5 dígitos).

**REQ-6:** El sistema debe enviar un correo electrónico de confirmación al usuario con el número de reclamo y las instrucciones para el seguimiento.

**REQ-7:** El sistema debe permitir registrar reclamos de forma anónima (sin proporcionar nombre, documento ni correo).

**REQ-8:** Los reclamos anónimos deben recibir un número de reclamo pero no deben enviar correo de confirmación.

**REQ-9:** Todos los campos obligatorios deben estar marcados con un asterisco (*) en la interfaz.

**REQ-10:** El sistema debe mostrar mensajes de error claros cuando un campo no cumpla con las validaciones.

**📋 Historia de Usuario:** [Ver Issue #1 - Registro de Reclamo Identificado](enlace-pendiente)  
**📋 Historia de Usuario:** [Ver Issue #2 - Registro de Reclamo Anónimo](enlace-pendiente)

---

## 4.2. Seguimiento de Reclamos

### 4.2.1. Descripción y Prioridad

El sistema debe proporcionar a los usuarios la capacidad de consultar el estado actual de sus reclamos y revisar el historial completo de actualizaciones. Esta funcionalidad es esencial para la transparencia y la satisfacción del usuario.

**Prioridad:** Alta

### 4.2.2. Secuencias de Estímulo/Respuesta

**Modalidad 1: Panel de Usuario Autenticado**
1. El usuario inicia sesión en el sistema
2. El sistema muestra el panel personal del usuario
3. El sistema lista todos los reclamos registrados por ese usuario
4. El usuario hace clic en un reclamo específico
5. El sistema muestra el detalle completo del reclamo con su historial

**Modalidad 2: Consulta por Número de Reclamo**
1. El usuario accede a la pantalla de consulta pública
2. El sistema muestra un formulario simple con un campo para el número de reclamo
3. El usuario ingresa el número de reclamo
4. El usuario hace clic en "Consultar"
5. El sistema busca el reclamo en la base de datos
6. El sistema muestra el estado actual del reclamo y las fechas clave (registro, última actualización)

### 4.2.3. Requerimientos Funcionales

**REQ-11:** El sistema debe mostrar en el panel de usuario una lista de todos los reclamos registrados por ese usuario.

**REQ-12:** La lista de reclamos debe mostrar: número de reclamo, categoría, estado actual, fecha de registro y fecha de última actualización.

**REQ-13:** El usuario debe poder hacer clic en cualquier reclamo de la lista para ver su detalle completo.

**REQ-14:** La vista de detalle debe mostrar toda la información del reclamo: descripción, evidencias adjuntas, estado actual y historial completo de cambios.

**REQ-15:** El sistema debe proporcionar una pantalla de consulta pública donde cualquier persona pueda ingresar un número de reclamo.

**REQ-16:** La consulta pública debe mostrar únicamente: número de reclamo, categoría, estado actual, fecha de registro y fecha de última actualización (sin mostrar datos personales).

**REQ-17:** Si el número de reclamo no existe, el sistema debe mostrar un mensaje claro indicando que no se encontró.

**REQ-18:** El historial debe mostrar todas las acciones realizadas sobre el reclamo en orden cronológico inverso (más reciente primero).

**📋 Historia de Usuario:** [Ver Issue #3 - Panel de Seguimiento para Usuario Autenticado](enlace-pendiente)  
**📋 Historia de Usuario:** [Ver Issue #4 - Consulta Pública por Número de Reclamo](enlace-pendiente)

---

## 4.3. Validación de Reclamos

### 4.3.1. Descripción y Prioridad

El sistema debe implementar un flujo de validación donde un agente de soporte (moderador) revisa cada reclamo nuevo antes de que sea marcado como "activo" y asignado para su atención. Esto asegura que solo reclamos legítimos y completos sean procesados.

**Prioridad:** Alta

### 4.3.2. Secuencias de Estímulo/Respuesta

1. Un nuevo reclamo es registrado y queda en estado "Pendiente de Validación"
2. Un agente de soporte accede al panel de validación
3. El sistema muestra una lista de reclamos pendientes de validación
4. El agente selecciona un reclamo para revisar
5. El sistema muestra el detalle completo del reclamo (descripción, evidencias, datos del usuario)
6. El agente revisa la información y decide aprobar o rechazar el reclamo
7. Si aprueba: el sistema cambia el estado a "Activo" y el reclamo queda disponible para asignación
8. Si rechaza: el sistema cambia el estado a "Rechazado" y registra el motivo del rechazo
9. El sistema envía una notificación al usuario informando la decisión

### 4.3.3. Requerimientos Funcionales

**REQ-19:** El sistema debe crear automáticamente todos los reclamos nuevos con el estado "Pendiente de Validación".

**REQ-20:** Solo los usuarios con rol de Agente o Administrador deben poder acceder al panel de validación.

**REQ-21:** El panel de validación debe mostrar una lista de todos los reclamos en estado "Pendiente de Validación".

**REQ-22:** El agente debe poder aprobar un reclamo, cambiando su estado a "Activo".

**REQ-23:** El agente debe poder rechazar un reclamo, cambiando su estado a "Rechazado" y proporcionando un motivo.

**REQ-24:** El sistema debe enviar una notificación por correo al usuario cuando su reclamo sea aprobado.

**REQ-25:** El sistema debe enviar una notificación por correo al usuario cuando su reclamo sea rechazado, incluyendo el motivo.

**REQ-26:** El sistema debe registrar en el historial quién validó el reclamo, cuándo y qué decisión tomó.

**📋 Historia de Usuario:** [Ver Issue #5 - Validación de Reclamos por Agente](enlace-pendiente)

---

## 4.4. Gestión de Usuarios y Roles

### 4.4.1. Descripción y Prioridad

El sistema debe implementar un modelo de control de acceso basado en roles (RBAC) con tres tipos de usuarios: Administrador, Agente de Soporte y Cliente. Cada rol tiene permisos específicos que determinan qué acciones puede realizar en el sistema.

**Prioridad:** Alta

### 4.4.2. Secuencias de Estímulo/Respuesta

**Creación de Usuario (por Administrador):**
1. El administrador accede al panel de gestión de usuarios
2. El sistema muestra una lista de todos los usuarios del sistema
3. El administrador hace clic en "Crear nuevo usuario"
4. El sistema muestra un formulario con los campos: nombre, correo, contraseña, rol
5. El administrador completa el formulario y selecciona el rol
6. El sistema valida los datos y crea el usuario
7. El sistema envía un correo al nuevo usuario con sus credenciales

**Asignación de Reclamo a Agente:**
1. Un administrador o agente accede al detalle de un reclamo activo
2. El sistema muestra la opción de asignar el reclamo a un agente
3. El usuario selecciona un agente de la lista de agentes disponibles
4. El sistema asigna el reclamo al agente seleccionado
5. El sistema envía una notificación al agente asignado

### 4.4.3. Requerimientos Funcionales

**REQ-27:** El sistema debe soportar tres roles de usuario: Administrador, Agente y Cliente.

**REQ-28:** Solo los Administradores deben poder crear, modificar y eliminar usuarios.

**REQ-29:** Solo los Administradores deben poder asignar roles a los usuarios.

**REQ-30:** Los Administradores deben tener acceso a todas las funcionalidades del sistema.

**REQ-31:** Los Agentes deben poder validar reclamos, actualizar estados, asignar reclamos y generar reportes parciales.

**REQ-32:** Los Clientes solo deben poder registrar reclamos y consultar sus propios reclamos.

**REQ-33:** El sistema debe permitir asignar un reclamo a un agente específico.

**REQ-34:** Un reclamo solo puede estar asignado a un agente a la vez.

**REQ-35:** El sistema debe permitir reasignar un reclamo de un agente a otro.

**REQ-36:** El sistema debe registrar en el historial todas las asignaciones y reasignaciones.

**📋 Historia de Usuario:** [Ver Issue #6 - Gestión de Usuarios por Administrador](enlace-pendiente)  
**📋 Historia de Usuario:** [Ver Issue #7 - Asignación de Reclamos a Agentes](enlace-pendiente)

---

## 4.5. Sistema de Notificaciones

### 4.5.1. Descripción y Prioridad

El sistema debe enviar notificaciones automáticas a los usuarios cuando ocurran eventos importantes relacionados con sus reclamos. Las notificaciones se envían por dos canales: correo electrónico y alertas dentro de la aplicación.

**Prioridad:** Media

### 4.5.2. Secuencias de Estímulo/Respuesta

1. Ocurre un evento que requiere notificación (registro de reclamo, cambio de estado, asignación, cierre)
2. El sistema identifica al usuario que debe ser notificado
3. El sistema genera el contenido de la notificación según el tipo de evento
4. El sistema envía un correo electrónico al usuario con la información del evento
5. Si el usuario tiene cuenta en el sistema, el sistema también crea una alerta interna
6. La próxima vez que el usuario inicie sesión, el sistema muestra las alertas pendientes

### 4.5.3. Requerimientos Funcionales

**REQ-37:** El sistema debe enviar una notificación por correo cuando un reclamo es registrado exitosamente.

**REQ-38:** El sistema debe enviar una notificación por correo cuando un reclamo cambia de estado.

**REQ-39:** El sistema debe enviar una notificación por correo cuando un reclamo es asignado a un agente.

**REQ-40:** El sistema debe enviar una notificación por correo cuando un reclamo es cerrado.

**REQ-41:** Las notificaciones por correo deben incluir: número de reclamo, evento que ocurrió, estado actual y enlace para consultar detalles.

**REQ-42:** El sistema debe crear alertas internas para usuarios autenticados cuando ocurran eventos en sus reclamos.

**REQ-43:** Las alertas internas deben mostrarse en el panel del usuario con un indicador visual (badge con número).

**REQ-44:** El usuario debe poder marcar las alertas como leídas.

**REQ-45:** El sistema no debe enviar correos a reclamos anónimos.

**📋 Historia de Usuario:** [Ver Issue #8 - Notificaciones Automáticas por Correo](enlace-pendiente)  
**📋 Historia de Usuario:** [Ver Issue #9 - Alertas Internas en el Panel](enlace-pendiente)

---

## 4.6. Generación de Reportes

### 4.6.1. Descripción y Prioridad

El sistema debe proporcionar herramientas de generación de reportes que permitan a los administradores y agentes analizar el desempeño del sistema y obtener estadísticas sobre los reclamos.

**Prioridad:** Media

### 4.6.2. Secuencias de Estímulo/Respuesta

1. Un administrador o agente accede al módulo de reportes
2. El sistema muestra un formulario con opciones de filtrado
3. El usuario selecciona los filtros deseados (tipo de reclamo, rango de fechas, estado, responsable)
4. El usuario hace clic en "Generar reporte"
5. El sistema consulta la base de datos aplicando los filtros
6. El sistema genera el reporte con tablas y gráficos
7. El sistema muestra el reporte en pantalla
8. El usuario puede exportar el reporte a PDF o Excel

### 4.6.3. Requerimientos Funcionales

**REQ-46:** El sistema debe permitir generar reportes filtrados por tipo de reclamo (Técnico, Administrativo, Servicio).

**REQ-47:** El sistema debe permitir generar reportes filtrados por estado (Pendiente, Activo, En Proceso, Cerrado, Rechazado).

**REQ-48:** El sistema debe permitir generar reportes filtrados por responsable asignado.

**REQ-49:** El sistema debe permitir generar reportes filtrados por rango de fechas.

**REQ-50:** El sistema debe calcular y mostrar el tiempo promedio de respuesta (desde registro hasta cierre).

**REQ-51:** El sistema debe mostrar el total de reclamos según los filtros aplicados.

**REQ-52:** El sistema debe mostrar la distribución de reclamos por estado en formato gráfico (gráfico de barras o pastel).

**REQ-53:** El sistema debe permitir exportar los reportes a formato PDF.

**REQ-54:** El sistema debe permitir exportar los reportes a formato Excel (.xlsx).

**REQ-55:** Los Agentes solo deben poder generar reportes de los reclamos asignados a ellos.

**REQ-56:** Los Administradores deben poder generar reportes de todos los reclamos del sistema.

**📋 Historia de Usuario:** [Ver Issue #10 - Generación de Reportes Administrativos](enlace-pendiente)  
**📋 Historia de Usuario:** [Ver Issue #11 - Exportación de Reportes a PDF/Excel](enlace-pendiente)

---

## 4.7. Trazabilidad y Auditoría

### 4.7.1. Descripción y Prioridad

El sistema debe registrar automáticamente todas las acciones realizadas sobre cada reclamo para proporcionar un historial completo y permitir auditorías.

**Prioridad:** Alta

### 4.7.2. Secuencias de Estímulo/Respuesta

1. Un usuario realiza una acción sobre un reclamo (crear, modificar, cambiar estado, asignar, cerrar)
2. El sistema ejecuta la acción solicitada
3. El sistema registra automáticamente en la tabla de historial: ID del reclamo, acción realizada, usuario que la realizó, fecha y hora, detalles adicionales
4. Cuando un usuario consulta el detalle de un reclamo, el sistema muestra el historial completo en orden cronológico

### 4.7.3. Requerimientos Funcionales

**REQ-57:** El sistema debe registrar automáticamente en el historial la creación de cada reclamo.

**REQ-58:** El sistema debe registrar en el historial cada cambio de estado de un reclamo.

**REQ-59:** El sistema debe registrar en el historial cada asignación o reasignación de un reclamo.

**REQ-60:** El sistema debe registrar en el historial el cierre de un reclamo.

**REQ-61:** El sistema debe registrar en el historial cualquier modificación a los datos del reclamo.

**REQ-62:** Cada entrada del historial debe incluir: fecha y hora exacta, usuario que realizó la acción, tipo de acción y detalles relevantes.

**REQ-63:** El historial debe mostrarse en orden cronológico inverso (más reciente primero).

**REQ-64:** El historial debe ser de solo lectura; los usuarios no deben poder modificar o eliminar entradas del historial.

**REQ-65:** Los Administradores deben poder consultar el historial completo de cualquier reclamo.

**REQ-66:** Los Agentes deben poder consultar el historial de los reclamos asignados a ellos.

**REQ-67:** Los Clientes deben poder consultar el historial de sus propios reclamos.

**📋 Historia de Usuario:** [Ver Issue #12 - Trazabilidad Completa de Acciones](enlace-pendiente)

---

## 4.8. Gestión de Estados de Reclamos

### 4.8.1. Descripción y Prioridad

El sistema debe implementar un flujo de estados que refleje el ciclo de vida de un reclamo desde su registro hasta su cierre.

**Prioridad:** Alta

### 4.8.2. Secuencias de Estímulo/Respuesta

1. Un agente accede al detalle de un reclamo
2. El sistema muestra el estado actual del reclamo
3. El agente selecciona la opción de cambiar estado
4. El sistema muestra los estados disponibles según el estado actual
5. El agente selecciona el nuevo estado
6. El agente opcionalmente agrega un comentario sobre el cambio
7. El sistema actualiza el estado del reclamo
8. El sistema registra el cambio en el historial
9. El sistema envía una notificación al usuario

### 4.8.3. Requerimientos Funcionales

**REQ-68:** El sistema debe soportar los siguientes estados: Pendiente de Validación, Activo, En Proceso, Cerrado, Rechazado.

**REQ-69:** Todo reclamo nuevo debe crearse en estado "Pendiente de Validación".

**REQ-70:** Solo los Agentes y Administradores deben poder cambiar el estado de un reclamo.

**REQ-71:** El sistema debe validar que las transiciones de estado sean lógicas (por ejemplo, no permitir pasar de Cerrado a Pendiente).

**REQ-72:** El sistema debe permitir agregar un comentario opcional al cambiar el estado.

**REQ-73:** El sistema debe mostrar el estado actual del reclamo de forma visual (con colores: verde para Cerrado, amarillo para En Proceso, etc.).

**REQ-74:** El sistema debe actualizar la fecha de última actualización cada vez que cambie el estado.

**📋 Historia de Usuario:** [Ver Issue #13 - Actualización de Estados por Agente](enlace-pendiente)

---

## Resumen de Requerimientos Funcionales

| ID | Característica | Prioridad | Issues Relacionados |
|----|----------------|-----------|---------------------|
| 4.1 | Registro de Reclamos | Alta | #1, #2 |
| 4.2 | Seguimiento de Reclamos | Alta | #3, #4 |
| 4.3 | Validación de Reclamos | Alta | #5 |
| 4.4 | Gestión de Usuarios y Roles | Alta | #6, #7 |
| 4.5 | Sistema de Notificaciones | Media | #8, #9 |
| 4.6 | Generación de Reportes | Media | #10, #11 |
| 4.7 | Trazabilidad y Auditoría | Alta | #12 |
| 4.8 | Gestión de Estados | Alta | #13 |

**Total de Requerimientos Específicos:** 74 (REQ-1 a REQ-74)

---

**[⬅️ Anterior: 3. Requerimientos de Interfaces Externas](3-Requerimientos-de-Interfaces-Externas)** | **[Volver al Índice](Home)** | **[Siguiente: 5. Otros Requerimientos No Funcionales ➡️](5-Otros-Requerimientos-No-Funcionales)**

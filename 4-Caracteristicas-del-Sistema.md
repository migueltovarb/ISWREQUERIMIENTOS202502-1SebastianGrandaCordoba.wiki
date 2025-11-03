# 4. Características del Sistema (Requerimientos Funcionales)

Esta sección describe las características funcionales del Sistema de Registro y Seguimiento de Reclamos. Los requerimientos están organizados en 7 módulos principales, cada uno representando un área funcional del sistema.

**Total de Requerimientos Funcionales: 27**

Cada requerimiento funcional tiene su correspondiente historia de usuario documentada en los Issues de GitHub, donde se incluyen los wireframes y criterios de aceptación detallados.

---

## 4.1. Módulo de Registro de Reclamos

Este módulo permite a los usuarios (identificados o anónimos) registrar nuevos reclamos en el sistema, adjuntar evidencias y recibir confirmación.

### 4.1.1. Descripción y Prioridad

**Prioridad: ALTA**

El registro de reclamos es la funcionalidad principal del sistema. Permite a los clientes reportar problemas, quejas o solicitudes de manera estructurada, con la posibilidad de adjuntar evidencias y recibir un número de seguimiento único.

### 4.1.2. Secuencias de Estímulo/Respuesta

**Flujo Principal - Registro Identificado:**
1. El usuario accede a la página de registro de reclamos
2. El sistema muestra el formulario de registro
3. El usuario completa los campos obligatorios (nombre, documento, correo, descripción, categoría)
4. El usuario opcionalmente adjunta evidencias (hasta 3 archivos)
5. El usuario hace clic en "Enviar Reclamo"
6. El sistema valida los datos ingresados
7. El sistema genera un número único de reclamo
8. El sistema muestra pantalla de confirmación con el número
9. El sistema envía email de confirmación al usuario
10. El reclamo queda en estado "Pendiente de Validación"

**Flujo Alternativo - Registro Anónimo:**
1. El usuario selecciona "Registrar reclamo anónimo"
2. El sistema muestra formulario simplificado (solo descripción y categoría)
3. El sistema muestra advertencia sobre limitaciones
4. El usuario completa el formulario y envía
5. El sistema genera número de reclamo y muestra confirmación

### 4.1.3. Requerimientos Funcionales

#### **RF-01: Formulario de Registro de Reclamo Identificado**

El sistema debe proporcionar un formulario completo para que los clientes registren reclamos proporcionando su información personal.

**Criterios específicos:**
- El formulario debe incluir campos para: nombre completo, número de documento, correo electrónico, descripción detallada y categoría del reclamo
- Todos los campos deben ser obligatorios
- El correo electrónico debe validarse con formato estándar (usuario@dominio.ext)
- Las categorías disponibles deben ser: Técnico, Administrativo, Servicio
- La descripción debe tener un mínimo de 50 caracteres

👉 **[Ver Historia de Usuario completa en Issue #1](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/1#issue-3580235920)**

---

#### **RF-02: Adjuntar Evidencias al Reclamo**

El sistema debe permitir a los usuarios adjuntar archivos como evidencia al registrar un reclamo.

**Criterios específicos:**
- Permitir adjuntar hasta 3 archivos por reclamo
- Formatos permitidos: PDF, JPG, PNG
- Tamaño máximo por archivo: 5 MB
- Mostrar preview de los archivos adjuntos antes de enviar
- Permitir eliminar archivos adjuntos antes del envío final

👉 **[Ver Historia de Usuario completa en Issue #2](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/2#issue-3580278275)**

---

#### **RF-03: Generación y Confirmación de Número de Reclamo**

Al enviar un reclamo, el sistema debe generar un número único de seguimiento y mostrar una pantalla de confirmación.

**Criterios específicos:**
- Generar número único con formato REC-YYYY-XXXXX (donde YYYY es el año y XXXXX es un consecutivo)
- Mostrar pantalla de confirmación con el número de reclamo destacado
- Guardar el reclamo en estado "Pendiente de Validación"
- Mostrar instrucciones claras sobre cómo realizar el seguimiento

👉 **[Ver Historia de Usuario completa en Issue #3](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/3#issue-3580281297)**

---

#### **RF-04: Notificación por Email de Registro**

El sistema debe enviar automáticamente un correo electrónico de confirmación al usuario cuando registre un reclamo.

**Criterios específicos:**
- Enviar email automáticamente tras registro exitoso
- Incluir número de reclamo en el asunto y cuerpo del email
- Incluir resumen del reclamo (categoría, descripción)
- Incluir enlace directo para consultar el estado del reclamo
- Incluir información de contacto del equipo de soporte

👉 **[Ver Historia de Usuario completa en Issue #4](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/4#issue-3580282805)**

---

#### **RF-05: Registro de Reclamo Anónimo**

El sistema debe permitir registrar reclamos de forma anónima sin proporcionar datos personales.

**Criterios específicos:**
- Formulario simplificado que solo solicita descripción y categoría
- Mostrar advertencia clara sobre limitaciones (no seguimiento personalizado, no notificaciones)
- Generar número de reclamo igual que en registros identificados
- No solicitar ni almacenar datos personales
- Permitir adjuntar evidencias de forma opcional

👉 **[Ver Historia de Usuario completa en Issue #5](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/5#issue-3580285861)**

---

#### **RF-06: Validación de Datos del Formulario**

El sistema debe validar todos los datos ingresados en el formulario antes de permitir el envío.

**Criterios específicos:**
- Validar formato de correo electrónico (expresión regular estándar)
- Validar que campos obligatorios no estén vacíos
- Validar longitud mínima de descripción (50 caracteres)
- Validar tamaño y formato de archivos adjuntos
- Mostrar mensajes de error claros, específicos y en español

👉 **[Ver Historia de Usuario completa en Issue #6](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/6#issue-3580288749)**

---

## 4.2. Módulo de Seguimiento de Reclamos

Este módulo permite a los usuarios consultar el estado de sus reclamos, ya sea a través de un panel autenticado o mediante consulta pública por número.

### 4.2.1. Descripción y Prioridad

**Prioridad: ALTA**

El seguimiento de reclamos es esencial para mantener a los usuarios informados sobre el progreso de sus casos. Ofrece dos modalidades: panel personalizado para usuarios registrados y consulta pública para usuarios anónimos.

### 4.2.2. Secuencias de Estímulo/Respuesta

**Flujo Principal - Panel Autenticado:**
1. El usuario inicia sesión en el sistema
2. El sistema redirige al panel de seguimiento
3. El sistema muestra lista de todos los reclamos del usuario
4. El usuario puede filtrar por estado o categoría
5. El usuario hace clic en un reclamo para ver detalles completos
6. El sistema muestra toda la información del reclamo y su historial

**Flujo Alternativo - Consulta Pública:**
1. El usuario accede a la página de consulta pública
2. El usuario ingresa el número de reclamo
3. El sistema busca el reclamo en la base de datos
4. El sistema muestra información básica del estado del reclamo

### 4.2.3. Requerimientos Funcionales

#### **RF-07: Panel de Seguimiento para Usuario Autenticado**

Los usuarios registrados deben poder ver todos sus reclamos en un panel personalizado.

**Criterios específicos:**
- Mostrar lista completa de todos los reclamos del usuario
- Mostrar información resumida: número, fecha, categoría, estado
- Incluir resumen de estados (total de reclamos, activos, cerrados, rechazados)
- Permitir filtros por estado y categoría
- Ordenar por fecha de registro (más recientes primero)

👉 **[Ver Historia de Usuario completa en Issue #7](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/7#issue-3580291021)**

---

#### **RF-08: Consulta Pública por Número de Reclamo**

Cualquier usuario (sin autenticación) debe poder consultar el estado de un reclamo ingresando su número.

**Criterios específicos:**
- Campo de búsqueda simple por número de reclamo
- Mostrar información básica: número, estado, fecha de registro
- No mostrar datos personales sensibles del reclamante
- Mostrar mensaje de error claro si el número no existe
- No requerir inicio de sesión

👉 **[Ver Historia de Usuario completa en Issue #8](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/8#issue-3580292627)**

---

#### **RF-09: Detalle Completo de un Reclamo**

El sistema debe mostrar toda la información detallada de un reclamo cuando el usuario lo seleccione.

**Criterios específicos:**
- Mostrar número, fecha, categoría, estado, descripción completa
- Mostrar evidencias adjuntas con opción de descarga
- Mostrar agente asignado (si aplica)
- Mostrar historial completo de cambios de estado
- Mostrar comentarios del agente (si hay)

👉 **[Ver Historia de Usuario completa en Issue #9](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/9#issue-3580294188)**

---

#### **RF-10: Búsqueda y Filtrado de Reclamos**

Los usuarios deben poder buscar y filtrar sus reclamos por diferentes criterios.

**Criterios específicos:**
- Filtro por estado (Pendiente, Activo, En Proceso, Cerrado, Rechazado)
- Filtro por categoría (Técnico, Administrativo, Servicio)
- Filtro por rango de fechas (fecha desde - fecha hasta)
- Búsqueda por número de reclamo
- Búsqueda por palabras clave en la descripción

👉 **[Ver Historia de Usuario completa en Issue #10](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/10#issue-3580297349)**

---

## 4.3. Módulo de Validación y Gestión de Reclamos

Este módulo permite a los agentes validar, asignar y gestionar el ciclo de vida de los reclamos.

### 4.3.1. Descripción y Prioridad

**Prioridad: ALTA**

La validación y gestión de reclamos es fundamental para el flujo de trabajo del sistema. Permite a los agentes revisar, aprobar, asignar y dar seguimiento a los reclamos.

### 4.3.2. Secuencias de Estímulo/Respuesta

**Flujo Principal - Validación:**
1. El agente accede al panel de validación
2. El sistema muestra lista de reclamos pendientes
3. El agente selecciona un reclamo para revisar
4. El agente revisa los detalles y evidencias
5. El agente aprueba o rechaza el reclamo
6. Si rechaza, el sistema solicita motivo obligatorio
7. El sistema actualiza el estado y registra la acción
8. El sistema envía notificación al usuario

**Flujo Principal - Asignación:**
1. El administrador/agente accede a un reclamo activo
2. El sistema muestra lista de agentes disponibles
3. El administrador selecciona un agente
4. El sistema asigna el reclamo y registra la acción
5. El sistema notifica al agente asignado

### 4.3.3. Requerimientos Funcionales

#### **RF-11: Panel de Validación para Agentes**

Los agentes deben tener un panel para revisar y validar reclamos pendientes.

**Criterios específicos:**
- Mostrar lista de todos los reclamos pendientes de validación
- Mostrar contador de reclamos pendientes
- Mostrar información resumida de cada reclamo (número, fecha, categoría)
- Permitir ver detalle completo antes de tomar decisión
- Ordenar por fecha de registro (más antiguos primero)

👉 **[Ver Historia de Usuario completa en Issue #11](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/11#issue-3580300185)**

---

#### **RF-12: Aprobar o Rechazar Reclamos**

Los agentes deben poder aprobar o rechazar reclamos pendientes de validación.

**Criterios específicos:**
- Botón "Aprobar" que cambia el estado a "Activo"
- Botón "Rechazar" que cambia el estado a "Rechazado"
- Solicitar motivo obligatorio al rechazar (mínimo 20 caracteres)
- Registrar acción en historial de trazabilidad con fecha, hora y usuario
- Enviar notificación automática al usuario

👉 **[Ver Historia de Usuario completa en Issue #12](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/12#issue-3580301214)**

---

#### **RF-13: Asignación de Reclamos a Agentes**

Los administradores y agentes deben poder asignar reclamos a agentes específicos para su atención.

**Criterios específicos:**
- Dropdown con lista de agentes disponibles
- Mostrar carga de trabajo actual de cada agente (número de reclamos asignados)
- Permitir reasignación a otro agente si es necesario
- Registrar asignación en historial de trazabilidad
- Notificar al agente asignado por email y alerta interna

👉 **[Ver Historia de Usuario completa en Issue #13](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/13#issue-3580303470)**

---

#### **RF-14: Actualización de Estado de Reclamos**

Los agentes deben poder actualizar el estado de los reclamos asignados a ellos.

**Criterios específicos:**
- Dropdown con estados disponibles: Activo, En Proceso, Cerrado
- Campo opcional para agregar comentario sobre el cambio de estado
- Solicitar confirmación al cerrar un reclamo
- Registrar cambio en historial de trazabilidad
- Enviar notificación automática al usuario

👉 **[Ver Historia de Usuario completa en Issue #14](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/14#issue-3580304733)**

---

#### **RF-15: Agregar Comentarios a Reclamos**

Los agentes deben poder agregar comentarios internos o visibles para el usuario en los reclamos.

**Criterios específicos:**
- Campo de texto para escribir el comentario
- Checkbox para marcar como "Visible para usuario" o "Interno"
- Mostrar autor y fecha/hora del comentario
- Permitir múltiples comentarios por reclamo
- Notificar al usuario solo si el comentario es visible

👉 **[Ver Historia de Usuario completa en Issue #15](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/15#issue-3580306844)**

---

## 4.4. Módulo de Gestión de Usuarios

Este módulo permite a los administradores gestionar las cuentas de usuario del sistema.

### 4.4.1. Descripción y Prioridad

**Prioridad: ALTA**

La gestión de usuarios es esencial para controlar el acceso al sistema y mantener la seguridad. Permite crear, editar y administrar cuentas con diferentes roles.

### 4.4.2. Secuencias de Estímulo/Respuesta

**Flujo Principal - Crear Usuario:**
1. El administrador accede al módulo de gestión de usuarios
2. El administrador hace clic en "Crear Nuevo Usuario"
3. El sistema muestra formulario de creación
4. El administrador completa los datos y selecciona el rol
5. El sistema valida que el correo no exista
6. El sistema crea el usuario y genera contraseña temporal
7. El sistema envía credenciales al nuevo usuario por email

### 4.4.3. Requerimientos Funcionales

#### **RF-16: Crear Nuevos Usuarios**

Los administradores deben poder crear nuevos usuarios del sistema y asignarles roles.

**Criterios específicos:**
- Formulario con campos: nombre completo, correo electrónico, contraseña inicial, rol
- Roles disponibles: Administrador, Agente, Cliente
- Validar que el correo no exista previamente en el sistema
- Opción de generar contraseña temporal automática
- Enviar email con credenciales al nuevo usuario

👉 **[Ver Historia de Usuario completa en Issue #16](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/16#issue-3580309219)**

---

#### **RF-17: Editar Información de Usuarios**

Los administradores deben poder editar la información de los usuarios existentes.

**Criterios específicos:**
- Permitir editar: nombre completo, correo electrónico, rol
- No permitir editar contraseña desde esta función (existe función separada)
- Validar que el nuevo correo no esté en uso por otro usuario
- Registrar cambios en log de auditoría
- Notificar al usuario si se cambia su rol

👉 **[Ver Historia de Usuario completa en Issue #17](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/17#issue-3580310492)**

---

#### **RF-18: Activar/Desactivar Usuarios**

Los administradores deben poder activar o desactivar cuentas de usuario.

**Criterios específicos:**
- Toggle de estado Activo/Inactivo en la tabla de usuarios
- Usuarios inactivos no pueden iniciar sesión en el sistema
- Mantener todos los datos del usuario al desactivar (no eliminar)
- Permitir reactivar usuarios desactivados
- Registrar cambio de estado en log de auditoría

👉 **[Ver Historia de Usuario completa en Issue #18](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/18#issue-3580311638)**

---

#### **RF-19: Listar y Buscar Usuarios**

Los administradores deben poder ver una lista de todos los usuarios y buscar usuarios específicos.

**Criterios específicos:**
- Tabla con columnas: nombre, correo, rol, estado, fecha de creación
- Filtro por rol (Todos, Administrador, Agente, Cliente)
- Filtro por estado (Todos, Activo, Inactivo)
- Búsqueda por nombre o correo electrónico
- Paginación si hay más de 20 usuarios

👉 **[Ver Historia de Usuario completa en Issue #19](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/19#issue-3580314667)**

---

## 4.5. Módulo de Notificaciones

Este módulo gestiona las notificaciones automáticas por email y las alertas internas del sistema.

### 4.5.1. Descripción y Prioridad

**Prioridad: MEDIA**

Las notificaciones mantienen a los usuarios informados sobre cambios importantes en sus reclamos, mejorando la comunicación y transparencia del sistema.

### 4.5.2. Secuencias de Estímulo/Respuesta

**Flujo Principal - Email:**
1. Ocurre un evento importante en un reclamo (registro, cambio de estado, etc.)
2. El sistema identifica al usuario afectado
3. El sistema genera el contenido del email según el tipo de evento
4. El sistema envía el email a través del servidor SMTP
5. El sistema registra el envío en el log

**Flujo Principal - Alerta Interna:**
1. Ocurre un evento importante
2. El sistema crea una notificación interna
3. El usuario ve el contador de notificaciones no leídas
4. El usuario hace clic en el ícono de notificaciones
5. El sistema muestra la lista de notificaciones

### 4.5.3. Requerimientos Funcionales

#### **RF-20: Notificaciones por Correo Electrónico**

El sistema debe enviar notificaciones automáticas por email cuando ocurran eventos importantes en un reclamo.

**Criterios específicos:**
- Enviar email al registrar un nuevo reclamo
- Enviar email al cambiar el estado del reclamo
- Enviar email al asignar o reasignar agente
- Enviar email al agregar un comentario visible para el usuario
- Enviar email al cerrar el reclamo

👉 **[Ver Historia de Usuario completa en Issue #20](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/20#issue-3580315726)**

---

#### **RF-21: Alertas Internas en el Panel**

Los usuarios autenticados deben ver alertas dentro del sistema cuando haya actualizaciones en sus reclamos.

**Criterios específicos:**
- Ícono de campana en la barra superior con contador de notificaciones no leídas
- Dropdown con lista de notificaciones recientes (últimas 5)
- Diferenciar visualmente notificaciones leídas y no leídas
- Marcar como leída automáticamente al hacer clic
- Enlace a "Ver todas las notificaciones"

👉 **[Ver Historia de Usuario completa en Issue #21](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/21#issue-3580317318)**

---

#### **RF-22: Centro de Notificaciones**

Los usuarios deben tener una página dedicada para ver todas sus notificaciones históricas.

**Criterios específicos:**
- Lista completa de todas las notificaciones del usuario
- Filtro por tipo (Registro, Cambio de estado, Asignación, Comentario, Cierre)
- Filtro por estado (Leídas, No leídas, Todas)
- Ordenar por fecha (más recientes primero)
- Botón "Marcar todas como leídas"

👉 **[Ver Historia de Usuario completa en Issue #22](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/22#issue-3580318258)**

---

## 4.6. Módulo de Reportes y Estadísticas

Este módulo permite a los administradores generar reportes, visualizar métricas y exportar datos.

### 4.6.1. Descripción y Prioridad

**Prioridad: MEDIA**

Los reportes y estadísticas proporcionan información valiosa para la toma de decisiones y el análisis del desempeño del sistema.

### 4.6.2. Secuencias de Estímulo/Respuesta

**Flujo Principal - Generar Reporte:**
1. El administrador accede al módulo de reportes
2. El administrador selecciona filtros (tipo, estado, responsable, fechas)
3. El administrador hace clic en "Generar Reporte"
4. El sistema procesa los datos según los filtros
5. El sistema muestra el reporte con gráficos y tablas
6. El administrador puede exportar a PDF o Excel

### 4.6.3. Requerimientos Funcionales

#### **RF-23: Generación de Reportes Administrativos**

Los administradores deben poder generar reportes con estadísticas y métricas del sistema.

**Criterios específicos:**
- Filtros disponibles: tipo de reclamo, estado, responsable, rango de fechas
- Métricas mostradas: total de reclamos, tiempo promedio de respuesta, cerrados, en proceso
- Gráficos: reclamos por estado (pie chart), reclamos por categoría (bar chart)
- Tabla de datos detallados
- Botón "Generar Reporte"

👉 **[Ver Historia de Usuario completa en Issue #23](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/23#issue-3580319376)**

---

#### **RF-24: Exportación de Reportes a PDF**

Los administradores deben poder exportar los reportes generados a formato PDF.

**Criterios específicos:**
- Botón "Exportar a PDF" visible en la vista de reporte
- Incluir todos los datos, gráficos y tablas del reporte
- Formato profesional con logo del sistema y encabezados
- Incluir fecha de generación y filtros aplicados
- Descarga automática del archivo PDF

👉 **[Ver Historia de Usuario completa en Issue #24](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/24#issue-3580320389)**

---

#### **RF-25: Exportación de Reportes a Excel**

Los administradores deben poder exportar los datos de los reportes a formato Excel.

**Criterios específicos:**
- Botón "Exportar a Excel" visible en la vista de reporte
- Incluir tabla de datos en formato editable
- Incluir hoja adicional con resumen de métricas
- Formato con encabezados y filtros de Excel
- Descarga automática del archivo .xlsx

👉 **[Ver Historia de Usuario completa en Issue #25](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/25#issue-3580321162)**

---

#### **RF-26: Dashboard de Métricas en Tiempo Real**

Los administradores deben tener un dashboard con métricas y estadísticas en tiempo real del sistema.

**Criterios específicos:**
- Tarjetas con métricas clave: total reclamos, pendientes, en proceso, cerrados hoy
- Gráfico de tendencia de reclamos por día (últimos 30 días)
- Gráfico de distribución por categoría (pie chart)
- Lista de agentes con su carga de trabajo actual
- Actualización automática cada 5 minutos

👉 **[Ver Historia de Usuario completa en Issue #26](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/26#issue-3580322051)**

---

## 4.7. Módulo de Trazabilidad y Auditoría

Este módulo garantiza la trazabilidad completa de todas las acciones realizadas en el sistema.

### 4.7.1. Descripción y Prioridad

**Prioridad: ALTA**

La trazabilidad es fundamental para cumplir con requisitos de auditoría y garantizar la transparencia del sistema.

### 4.7.2. Secuencias de Estímulo/Respuesta

**Flujo Principal:**
1. El usuario accede al detalle de un reclamo
2. El usuario hace clic en la pestaña "Historial"
3. El sistema muestra timeline vertical con todas las acciones
4. El usuario puede ver detalles de cada acción (fecha, hora, usuario, descripción)

### 4.7.3. Requerimientos Funcionales

#### **RF-27: Historial Completo de Acciones (Trazabilidad)**

El sistema debe registrar y mostrar un historial completo de todas las acciones realizadas sobre cada reclamo.

**Criterios específicos:**
- Timeline vertical con todas las acciones en orden cronológico
- Registrar: creación, aprobación/rechazo, asignación, cambio de estado, comentarios, cierre
- Mostrar para cada acción: fecha y hora exacta, usuario responsable, descripción detallada
- Iconos diferenciados por tipo de acción
- No permitir editar o eliminar registros del historial (inmutabilidad)

👉 **[Ver Historia de Usuario completa en Issue #27](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba/issues/27#issue-3580323240)**

---

## 📊 Resumen de Requerimientos Funcionales

| Módulo | Cantidad de RF | Rango de IDs | Prioridad |
|--------|----------------|--------------|-----------|
| Registro de Reclamos | 6 | RF-01 a RF-06 | Alta |
| Seguimiento de Reclamos | 4 | RF-07 a RF-10 | Alta |
| Validación y Gestión | 5 | RF-11 a RF-15 | Alta |
| Gestión de Usuarios | 4 | RF-16 a RF-19 | Alta |
| Notificaciones | 3 | RF-20 a RF-22 | Media |
| Reportes y Estadísticas | 4 | RF-23 a RF-26 | Media |
| Trazabilidad | 1 | RF-27 | Alta |
| **TOTAL** | **27** | **RF-01 a RF-27** | - |

---

**[⬅️ Anterior: 3. Requerimientos de Interfaces Externas](3-Requerimientos-de-Interfaces-Externas)** | **[Volver al Índice](Home)** | **[Siguiente: 5. Otros Requerimientos No Funcionales ➡️](5-Otros-Requerimientos-No-Funcionales)**

# 2. Descripción General

## 2.1. Perspectiva del Producto

El Sistema de Registro y Seguimiento de Reclamos es una aplicación web independiente y autocontenida, diseñada específicamente para gestionar el ciclo completo de reclamos de clientes. No es un componente de un sistema más grande, sino una solución integral que puede operar de manera autónoma o, en una fase posterior, integrarse con sistemas institucionales existentes como plataformas de gestión de usuarios o servicios de correo corporativo.

El sistema opera bajo una arquitectura cliente-servidor, donde los usuarios acceden a través de navegadores web desde diferentes dispositivos (computadores de escritorio, tablets y smartphones). La aplicación es completamente responsive, adaptándose automáticamente al tamaño de pantalla del dispositivo utilizado.

### Diagrama General del Sistema

El siguiente diagrama ilustra la arquitectura de alto nivel del sistema, mostrando los componentes principales y sus interacciones:

<img width="5929" height="4170" alt="diagrama_arquitectura_hd" src="https://github.com/user-attachments/assets/12f76016-6a22-4785-a66b-3029082dd9eb" />


_Instrucciones para insertar el diagrama:_
1. _Haz clic en "Edit" en esta página_
2. _Arrastra y suelta la imagen del diagrama general directamente en el editor_
3. _La imagen se subirá automáticamente y aparecerá en formato `![nombre](url)`_
4. _Guarda la página_

### Componentes Principales

El sistema está compuesto por los siguientes componentes principales:

**Frontend (Interfaz de Usuario):** Aplicación web responsive desarrollada con HTML, CSS y JavaScript que proporciona las interfaces para que los usuarios registren reclamos, los agentes los gestionen y los administradores supervisen el sistema.

**Backend (Lógica de Negocio):** Servidor de aplicaciones desarrollado en Python que procesa las solicitudes, aplica las reglas de negocio, gestiona la autenticación y autorización, y coordina las operaciones entre los diferentes componentes.

**Base de Datos:** Sistema de gestión de base de datos relacional (PostgreSQL o MySQL) que almacena toda la información del sistema: usuarios, reclamos, evidencias, historial de acciones y configuraciones.

**Sistema de Notificaciones:** Módulo automatizado que envía notificaciones por correo electrónico a los usuarios cuando hay cambios en el estado de sus reclamos, utilizando un servidor SMTP.

**Almacenamiento de Archivos:** Sistema de almacenamiento para las evidencias adjuntas a los reclamos (documentos PDF, imágenes JPG/PNG).

### Interfaces Externas

El sistema interactúa con los siguientes sistemas externos:

**Servidor SMTP:** Para el envío de notificaciones por correo electrónico. En una primera fase, se utilizará un servidor SMTP estándar. En fases posteriores, se podrá integrar con el servidor de correo corporativo de la institución.

**Navegadores Web:** El sistema es compatible con las versiones recientes de los principales navegadores (Chrome, Firefox, Safari, Edge).

**Integración Futura (Fase 2):** El sistema está diseñado con una arquitectura que permite su futura integración con sistemas institucionales de gestión de usuarios y otros sistemas corporativos mediante APIs REST.

## 2.2. Funciones del Producto

El sistema proporciona las siguientes funciones principales, organizadas por área funcional:

### Gestión de Reclamos

El sistema permite a los usuarios registrar nuevos reclamos proporcionando información básica (nombre, documento, correo, descripción) y categorizándolos según su naturaleza (técnico, administrativo, servicio). Los usuarios pueden adjuntar evidencias en formato PDF, JPG o PNG para respaldar sus reclamos. El sistema genera automáticamente un número único de reclamo que permite su seguimiento posterior.

Los reclamos pueden registrarse de forma identificada o anónima. Los reclamos anónimos no permiten seguimiento personalizado a través del panel de usuario, pero sí pueden consultarse mediante el número de reclamo.

### Seguimiento y Consulta

Los usuarios autenticados pueden acceder a un panel personalizado donde visualizan todos sus reclamos, su estado actual y el historial de actualizaciones. Los usuarios no registrados o aquellos que prefieren no autenticarse pueden consultar el estado de un reclamo específico ingresando su número único.

### Validación y Flujo de Trabajo

Todos los reclamos nuevos pasan por un proceso de validación inicial realizado por un moderador (agente de soporte) antes de ser marcados como "activos". Este flujo asegura que solo reclamos legítimos y completos sean procesados por el sistema. Una vez validado, el reclamo puede ser asignado a un agente específico para su atención.

### Gestión de Usuarios y Roles

El sistema implementa un modelo de control de acceso basado en roles (RBAC) con tres tipos de usuarios: Administradores (gestionan usuarios, configuraciones y acceden a todos los reportes), Agentes de Soporte (atienden reclamos, actualizan estados, validan nuevos reclamos y generan reportes parciales) y Clientes (registran y consultan sus propios reclamos).

### Notificaciones Automáticas

El sistema envía notificaciones automáticas por correo electrónico cuando ocurren eventos importantes: registro exitoso de un reclamo, cambio de estado del reclamo, asignación a un agente, y cierre del reclamo. Adicionalmente, los usuarios autenticados reciben alertas dentro del panel de la aplicación.

### Generación de Reportes

Los administradores y agentes pueden generar reportes estadísticos y analíticos filtrados por diferentes criterios: tipo de reclamo, tiempo promedio de respuesta, responsable asignado, estado actual y rango de fechas. Los reportes pueden exportarse en formatos PDF y Excel para su análisis externo.

### Trazabilidad y Auditoría

El sistema registra automáticamente todas las acciones realizadas sobre cada reclamo: quién lo creó, quién lo modificó, quién cambió su estado, quién lo asignó, y cuándo ocurrió cada acción. Esta trazabilidad completa permite auditorías y análisis de rendimiento del equipo de soporte.

## 2.3. Clases de Usuarios y Características

El sistema está diseñado para atender a tres clases principales de usuarios, cada una con características, necesidades y niveles de experiencia diferentes:

### Cliente o Usuario Final

**Características:** Personas que necesitan presentar un reclamo sobre un producto, servicio o situación. Pueden tener diferentes niveles de alfabetización digital, desde usuarios básicos hasta avanzados. Acceden al sistema ocasionalmente, solo cuando necesitan registrar o consultar un reclamo.

**Frecuencia de Uso:** Baja a media. Pueden usar el sistema una o pocas veces al año.

**Funciones que Utilizan:** Registro de reclamos, adjuntar evidencias, consulta de estado, visualización de historial, recepción de notificaciones.

**Nivel Técnico:** Básico a intermedio. La interfaz debe ser intuitiva y autoexplicativa.

**Prioridad:** Alta. Son los usuarios principales del sistema y su experiencia determina el éxito de la plataforma.

### Agente de Soporte

**Características:** Personal del equipo de atención al cliente o soporte técnico encargado de atender y resolver los reclamos. Tienen conocimiento técnico intermedio y están familiarizados con procesos de gestión de casos. Utilizan el sistema diariamente como parte de su trabajo.

**Frecuencia de Uso:** Alta. Usan el sistema durante toda su jornada laboral.

**Funciones que Utilizan:** Validación de reclamos nuevos, asignación de reclamos, actualización de estados, comunicación con clientes, generación de reportes parciales, consulta de historial y trazabilidad.

**Nivel Técnico:** Intermedio a avanzado. Requieren herramientas eficientes que les permitan gestionar múltiples casos simultáneamente.

**Prioridad:** Alta. Su eficiencia en el uso del sistema impacta directamente en los tiempos de respuesta y la satisfacción del cliente.

### Administrador

**Características:** Personal de gestión o supervisión responsable de la administración general del sistema. Tienen conocimiento técnico avanzado y necesitan visibilidad completa de las operaciones. Utilizan el sistema regularmente para supervisión y análisis.

**Frecuencia de Uso:** Media a alta. Acceden diariamente para supervisión, pero no todo el tiempo.

**Funciones que Utilizan:** Gestión de usuarios (crear, modificar, eliminar), asignación de roles y permisos, configuración de parámetros del sistema, generación de reportes completos, análisis de métricas y tendencias, auditoría de acciones.

**Nivel Técnico:** Avanzado. Requieren herramientas de análisis y configuración detalladas.

**Prioridad:** Media-Alta. Su trabajo es crítico para la operación del sistema, pero son menos numerosos que los otros tipos de usuarios.

## 2.4. Entorno Operativo

El sistema está diseñado para operar en el siguiente entorno:

**Plataforma de Despliegue:** Servidor web con sistema operativo Linux (Ubuntu Server 20.04 o superior) o Windows Server 2019 o superior.

**Servidor de Aplicaciones:** Python 3.8 o superior con framework Flask o Django para el backend.

**Base de Datos:** PostgreSQL 12 o superior, o MySQL 8.0 o superior.

**Servidor Web:** Nginx o Apache para servir la aplicación y gestionar las conexiones.

**Navegadores Compatibles:** El sistema es compatible con las versiones recientes (últimas dos versiones) de Google Chrome, Mozilla Firefox, Safari, Microsoft Edge y Opera.

**Dispositivos Cliente:** El sistema debe funcionar correctamente en computadores de escritorio, laptops, tablets y smartphones con resoluciones desde 320px (móviles pequeños) hasta 4K.

**Conectividad:** El sistema requiere conexión a Internet para su funcionamiento. Se recomienda un ancho de banda mínimo de 2 Mbps para una experiencia óptima.

**Servidor SMTP:** Servidor de correo electrónico para envío de notificaciones (puede ser un servicio externo como SendGrid, Mailgun o el servidor SMTP corporativo).

## 2.5. Restricciones de Diseño e Implementación

El diseño e implementación del sistema están sujetos a las siguientes restricciones:

**Tecnologías Obligatorias:** El backend debe desarrollarse en Python utilizando Flask o Django. El frontend debe utilizar HTML5, CSS3 y JavaScript estándar. La base de datos debe ser relacional (PostgreSQL o MySQL).

**Seguridad:** Las contraseñas deben cifrarse utilizando bcrypt con un factor de trabajo mínimo de 10. El sistema debe implementar protección contra ataques comunes (SQL Injection, XSS, CSRF). Las sesiones deben tener un tiempo de expiración por inactividad.

**Cumplimiento Normativo:** El sistema debe cumplir con la Ley de Habeas Data en cuanto al tratamiento de datos personales. Debe implementar mecanismos de consentimiento informado, permitir el acceso, rectificación y cancelación de datos personales, y garantizar la confidencialidad de la información.

**Rendimiento:** El sistema debe responder en menos de 2 segundos para operaciones estándar y menos de 5 segundos para reportes complejos. Debe soportar al menos 50-100 usuarios simultáneos sin degradación del rendimiento, con capacidad de escalar hasta 500 usuarios.

**Accesibilidad:** La interfaz debe ser responsive y adaptarse a diferentes tamaños de pantalla. Debe seguir principios básicos de accesibilidad web (contraste de colores, tamaño de fuente legible, navegación por teclado).

**Idioma:** El sistema debe operar en idioma español. La arquitectura debe permitir la internacionalización para futuras expansiones a otros idiomas.

**Formatos de Archivo:** El sistema solo debe aceptar archivos PDF, JPG y PNG como evidencias, con un tamaño máximo de 5MB por archivo y un máximo de 3 archivos por reclamo.

## 2.6. Documentación del Usuario

El sistema incluirá la siguiente documentación para los usuarios:

**Manual de Usuario para Clientes:** Guía paso a paso sobre cómo registrar un reclamo, adjuntar evidencias, consultar el estado y utilizar el panel de seguimiento. Incluirá capturas de pantalla y ejemplos prácticos.

**Manual de Usuario para Agentes:** Documentación detallada sobre cómo validar reclamos, asignarlos, actualizar estados, comunicarse con clientes y generar reportes. Incluirá mejores prácticas y flujos de trabajo recomendados.

**Manual de Administrador:** Guía completa sobre la gestión de usuarios, configuración del sistema, interpretación de reportes y métricas, y procedimientos de mantenimiento.

**Ayuda en Línea:** Sistema de ayuda contextual integrado en la aplicación que proporciona información relevante según la pantalla o acción que el usuario esté realizando.

**Preguntas Frecuentes (FAQ):** Sección con respuestas a las preguntas más comunes de los usuarios, accesible desde la interfaz principal.

**Videos Tutoriales:** Serie de videos cortos (2-3 minutos) que demuestran las funciones principales del sistema para usuarios con preferencia por contenido audiovisual.

## 2.7. Asunciones y Dependencias

El desarrollo y operación del sistema se basan en las siguientes asunciones y dependencias:

**Asunciones:**

Se asume que los usuarios tienen acceso a Internet y a un dispositivo con navegador web actualizado. Se asume que la organización cuenta con infraestructura básica de servidores para el despliegue del sistema, o bien, presupuesto para servicios de hosting en la nube. Se asume que existe personal disponible para desempeñar los roles de Agente de Soporte y Administrador. Se asume que los usuarios proporcionarán información veraz al registrar sus reclamos.

**Dependencias:**

El sistema depende de un servidor SMTP funcional para el envío de notificaciones por correo electrónico. Si este servicio falla, las notificaciones no se enviarán, aunque el sistema seguirá operando. El sistema depende de la disponibilidad de la base de datos. Si la base de datos no está disponible, el sistema no podrá operar. El sistema depende de la conectividad a Internet tanto del servidor como de los clientes. Sin Internet, el sistema no es accesible. En una fase posterior, si se implementa la integración con sistemas institucionales, el sistema dependerá de la disponibilidad y compatibilidad de las APIs de esos sistemas externos.

---

**[⬅️ Anterior: 1. Introducción](1-Introduccion)** | **[Volver al Índice](Home)** | **[Siguiente: 3. Requerimientos de Interfaces Externas ➡️](3-Requerimientos-de-Interfaces-Externas)**

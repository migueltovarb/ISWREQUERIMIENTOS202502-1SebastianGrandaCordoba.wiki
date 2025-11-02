# 5. Otros Requerimientos No Funcionales

Los requerimientos no funcionales definen las cualidades y restricciones del sistema que no están directamente relacionadas con funcionalidades específicas, sino con aspectos como rendimiento, seguridad, usabilidad y cumplimiento normativo. Estos requerimientos son críticos para garantizar que el sistema sea confiable, eficiente y cumpla con las expectativas de los usuarios y las regulaciones aplicables.

---

## 5.1. Requerimientos de Rendimiento

El sistema debe operar de manera eficiente y responder rápidamente a las solicitudes de los usuarios, incluso bajo condiciones de carga moderada a alta.

### RNF-01: Tiempo de Respuesta para Operaciones Estándar

**Descripción:** El sistema debe responder a las operaciones estándar (consultas, envío de formularios, navegación entre páginas) en un tiempo máximo de 2 segundos desde que el usuario realiza la acción hasta que recibe la respuesta completa.

**Justificación:** Los usuarios esperan respuestas rápidas en aplicaciones web modernas. Un tiempo de respuesta superior a 2 segundos puede generar frustración y percepción de lentitud.

**Métrica de Verificación:** Tiempo transcurrido desde el envío de la petición HTTP hasta la recepción completa de la respuesta, medido en el navegador del cliente.

**Prioridad:** Alta

### RNF-02: Tiempo de Respuesta para Consultas Complejas

**Descripción:** Las operaciones complejas como la generación de reportes con múltiples filtros, consultas con grandes volúmenes de datos o exportación de archivos deben completarse en un tiempo máximo de 5 segundos.

**Justificación:** Las operaciones complejas requieren más procesamiento, pero aún así deben mantenerse dentro de un tiempo razonable para no interrumpir el flujo de trabajo del usuario.

**Métrica de Verificación:** Tiempo total de procesamiento desde la solicitud hasta la entrega del resultado o archivo generado.

**Prioridad:** Media

### RNF-03: Capacidad de Usuarios Simultáneos

**Descripción:** El sistema debe soportar un promedio de 50 a 100 usuarios simultáneos sin degradación perceptible del rendimiento (sin que los tiempos de respuesta excedan los límites establecidos en RNF-01 y RNF-02).

**Justificación:** Este es el volumen esperado de usuarios durante las horas pico de operación del sistema.

**Métrica de Verificación:** Número de usuarios activos concurrentemente realizando operaciones en el sistema, medido mediante pruebas de carga.

**Prioridad:** Alta

### RNF-04: Escalabilidad

**Descripción:** El sistema debe ser capaz de escalar hasta soportar 500 usuarios simultáneos sin pérdida significativa de rendimiento, mediante la adición de recursos de hardware (escalamiento vertical) o la distribución de carga (escalamiento horizontal).

**Justificación:** El sistema debe estar preparado para crecer si la organización expande sus servicios o aumenta su base de usuarios.

**Métrica de Verificación:** Capacidad demostrada mediante pruebas de estrés con 500 usuarios virtuales simultáneos.

**Prioridad:** Media

### RNF-05: Optimización de Recursos

**Descripción:** El sistema debe hacer uso eficiente de los recursos del servidor (CPU, memoria, ancho de banda) para minimizar los costos de infraestructura.

**Justificación:** Un uso eficiente de recursos permite operar el sistema con hardware de menor costo y reduce los gastos operativos.

**Implementación:** Uso de caché para consultas frecuentes, compresión GZIP para respuestas HTTP, lazy loading de imágenes, pool de conexiones a base de datos.

**Prioridad:** Baja

---

## 5.2. Requerimientos de Seguridad

La seguridad es fundamental para proteger la información sensible de los usuarios y prevenir accesos no autorizados o ataques maliciosos.

### RNF-06: Cifrado de Contraseñas

**Descripción:** Todas las contraseñas de usuario deben almacenarse en la base de datos utilizando el algoritmo de cifrado bcrypt con un factor de trabajo (cost factor) mínimo de 10.

**Justificación:** Bcrypt es un algoritmo de hashing diseñado específicamente para contraseñas, resistente a ataques de fuerza bruta y rainbow tables.

**Métrica de Verificación:** Inspección del código y de la base de datos para confirmar que no existen contraseñas en texto plano.

**Prioridad:** Alta (Crítica)

### RNF-07: Autenticación y Control de Acceso

**Descripción:** El sistema debe implementar un mecanismo de autenticación robusto que verifique la identidad de los usuarios mediante correo electrónico y contraseña, y debe controlar el acceso a las funcionalidades según el rol del usuario (RBAC - Role-Based Access Control).

**Justificación:** Solo los usuarios autorizados deben poder acceder a funcionalidades sensibles como la gestión de usuarios o la validación de reclamos.

**Implementación:** Sesiones seguras con tokens, expiración de sesión por inactividad (30 minutos), verificación de permisos en cada operación.

**Prioridad:** Alta (Crítica)

### RNF-08: Protección contra Ataques Comunes

**Descripción:** El sistema debe implementar medidas de protección contra los ataques web más comunes:

- **SQL Injection:** Uso de consultas parametrizadas y ORM para todas las interacciones con la base de datos.
- **Cross-Site Scripting (XSS):** Sanitización y escape de todas las entradas de usuario antes de mostrarlas en el navegador.
- **Cross-Site Request Forgery (CSRF):** Implementación de tokens CSRF en todos los formularios.
- **Clickjacking:** Uso de headers HTTP `X-Frame-Options` o `Content-Security-Policy`.

**Justificación:** Estos ataques son frecuentes y pueden comprometer la seguridad de los datos y la integridad del sistema.

**Prioridad:** Alta (Crítica)

### RNF-09: Comunicación Segura (HTTPS)

**Descripción:** En el entorno de producción, todas las comunicaciones entre el cliente y el servidor deben realizarse mediante HTTPS con un certificado SSL/TLS válido.

**Justificación:** HTTPS cifra los datos en tránsito, protegiendo información sensible como contraseñas y datos personales de ser interceptados.

**Métrica de Verificación:** Todas las URLs del sistema en producción deben usar el protocolo `https://`.

**Prioridad:** Alta (Crítica)

### RNF-10: Políticas de Contraseñas

**Descripción:** El sistema debe exigir que las contraseñas de los usuarios cumplan con los siguientes requisitos mínimos:
- Longitud mínima de 8 caracteres
- Al menos una letra mayúscula
- Al menos una letra minúscula
- Al menos un número
- Al menos un carácter especial (opcional pero recomendado)

**Justificación:** Contraseñas robustas reducen significativamente el riesgo de accesos no autorizados mediante ataques de fuerza bruta o adivinación.

**Prioridad:** Media

### RNF-11: Limitación de Intentos de Inicio de Sesión

**Descripción:** El sistema debe bloquear temporalmente una cuenta después de 5 intentos fallidos consecutivos de inicio de sesión, durante un período de 15 minutos.

**Justificación:** Previene ataques de fuerza bruta contra las cuentas de usuario.

**Prioridad:** Media

### RNF-12: Expiración de Sesiones

**Descripción:** Las sesiones de usuario deben expirar automáticamente después de 30 minutos de inactividad. El usuario debe ser redirigido a la pantalla de inicio de sesión.

**Justificación:** Previene accesos no autorizados en caso de que un usuario deje su sesión abierta en un dispositivo compartido o público.

**Prioridad:** Media

---

## 5.3. Atributos de Calidad del Software

Estos atributos definen las características cualitativas que el sistema debe poseer para garantizar una buena experiencia de usuario y facilitar su mantenimiento.

### RNF-13: Usabilidad

**Descripción:** La interfaz de usuario debe ser intuitiva y fácil de usar, permitiendo que un usuario nuevo pueda registrar un reclamo sin necesidad de capacitación previa.

**Métrica de Verificación:** Al menos el 80% de los usuarios de prueba deben poder completar exitosamente el registro de un reclamo en su primer intento, sin ayuda externa.

**Implementación:** Diseño centrado en el usuario, mensajes claros, validación en tiempo real, ayuda contextual.

**Prioridad:** Alta

### RNF-14: Accesibilidad Web

**Descripción:** El sistema debe seguir las pautas básicas de accesibilidad web (WCAG 2.1 nivel AA) para garantizar que personas con discapacidades puedan utilizar el sistema.

**Requisitos Específicos:**
- Contraste de color mínimo de 4.5:1 para texto normal y 3:1 para texto grande
- Navegación completa mediante teclado (sin necesidad de mouse)
- Etiquetas descriptivas en todos los campos de formulario para lectores de pantalla
- Textos alternativos (alt) en todas las imágenes informativas

**Prioridad:** Media

### RNF-15: Compatibilidad con Navegadores

**Descripción:** El sistema debe funcionar correctamente en las versiones recientes (últimas dos versiones estables) de los principales navegadores web: Google Chrome, Mozilla Firefox, Safari, Microsoft Edge y Opera.

**Métrica de Verificación:** Pruebas funcionales en cada navegador soportado.

**Prioridad:** Alta

### RNF-16: Diseño Responsive

**Descripción:** La interfaz de usuario debe adaptarse automáticamente a diferentes tamaños de pantalla, desde dispositivos móviles pequeños (320px de ancho) hasta monitores de escritorio de alta resolución (4K).

**Justificación:** Los usuarios acceden al sistema desde diversos dispositivos, y la experiencia debe ser consistente y funcional en todos ellos.

**Métrica de Verificación:** Pruebas visuales y funcionales en dispositivos con resoluciones de 320px, 768px, 1024px, 1920px y 3840px de ancho.

**Prioridad:** Alta

### RNF-17: Mantenibilidad

**Descripción:** El código del sistema debe estar bien estructurado, documentado y seguir las mejores prácticas de desarrollo para facilitar su mantenimiento y evolución futura.

**Implementación:**
- Código modular y reutilizable
- Comentarios en funciones complejas
- Nombres de variables y funciones descriptivos
- Separación clara entre lógica de negocio, acceso a datos y presentación (patrón MVC o similar)

**Prioridad:** Media

### RNF-18: Disponibilidad

**Descripción:** El sistema debe estar disponible para su uso al menos el 99% del tiempo durante el horario laboral (8:00 AM a 6:00 PM, lunes a viernes), excluyendo ventanas de mantenimiento programado.

**Justificación:** Los usuarios deben poder acceder al sistema cuando lo necesiten, especialmente durante las horas de trabajo.

**Métrica de Verificación:** Uptime = (Tiempo Total - Tiempo de Inactividad) / Tiempo Total × 100

**Prioridad:** Media

### RNF-19: Portabilidad

**Descripción:** El sistema debe poder desplegarse tanto en servidores Linux (Ubuntu Server) como en servidores Windows Server sin modificaciones significativas en el código.

**Justificación:** Proporciona flexibilidad a la organización para elegir la plataforma de servidor según sus preferencias o infraestructura existente.

**Prioridad:** Baja

---

## 5.4. Reglas de Negocio y Cumplimiento Normativo

El sistema debe cumplir con las regulaciones legales aplicables, especialmente en lo referente a la protección de datos personales.

### RNF-20: Cumplimiento de la Ley de Habeas Data

**Descripción:** El sistema debe cumplir con todos los principios y requisitos establecidos en la Ley de Habeas Data en cuanto al tratamiento de datos personales.

**Principios a Cumplir:**

**Principio de Finalidad:** Los datos personales solo deben recolectarse para el propósito específico de gestionar reclamos, y no deben usarse para otros fines sin consentimiento del usuario.

**Principio de Necesidad:** Solo se deben recolectar los datos estrictamente necesarios para la gestión del reclamo (nombre, documento, correo, descripción).

**Principio de Veracidad:** El sistema debe permitir a los usuarios actualizar sus datos personales si estos son incorrectos.

**Principio de Transparencia:** El sistema debe informar claramente a los usuarios qué datos se recolectan, para qué se usan y quién tiene acceso a ellos, mediante una política de privacidad visible.

**Principio de Acceso:** Los usuarios deben poder consultar todos los datos personales que el sistema tiene almacenados sobre ellos.

**Principio de Seguridad:** Los datos personales deben protegerse mediante medidas técnicas y organizativas adecuadas (cifrado, control de acceso, auditoría).

**Prioridad:** Alta (Crítica - Requisito Legal)

### RNF-21: Consentimiento Informado

**Descripción:** Antes de registrar un reclamo, el sistema debe mostrar al usuario una política de privacidad clara y solicitar su consentimiento explícito para el tratamiento de sus datos personales.

**Implementación:** Checkbox obligatorio en el formulario de registro con enlace a la política de privacidad completa.

**Prioridad:** Alta (Crítica - Requisito Legal)

### RNF-22: Derecho de Rectificación y Cancelación

**Descripción:** El sistema debe proporcionar mecanismos para que los usuarios puedan:
- Solicitar la corrección de sus datos personales si son incorrectos
- Solicitar la eliminación de sus datos personales (derecho al olvido), sujeto a las obligaciones legales de retención de información

**Implementación:** Formulario de contacto o funcionalidad en el panel de usuario para solicitar estas acciones.

**Prioridad:** Media (Requisito Legal)

### RNF-23: Retención de Datos

**Descripción:** Los datos de reclamos cerrados deben conservarse en el sistema durante un período mínimo de 2 años para fines de auditoría y análisis, después del cual pueden ser archivados o eliminados según las políticas de la organización.

**Justificación:** Balance entre el cumplimiento de obligaciones legales/contractuales y el principio de minimización de datos.

**Prioridad:** Baja

### RNF-24: Auditoría y Trazabilidad de Acceso a Datos Personales

**Descripción:** El sistema debe registrar en un log de auditoría todos los accesos a datos personales sensibles, incluyendo quién accedió, cuándo y qué datos consultó.

**Justificación:** Permite detectar accesos no autorizados y cumplir con requisitos de auditoría de protección de datos.

**Prioridad:** Media

---

## 5.5. Requerimientos de Mantenimiento y Respaldo

Estos requerimientos aseguran la continuidad del servicio y la recuperación ante fallos.

### RNF-25: Copias de Seguridad Automáticas

**Descripción:** El sistema debe realizar copias de seguridad automáticas de la base de datos de forma diaria, preferiblemente durante horas de baja actividad (por ejemplo, 2:00 AM).

**Justificación:** Protege contra pérdida de datos por fallos de hardware, errores humanos o ataques.

**Implementación:** Script automatizado que realiza un dump de la base de datos y lo almacena en un servidor de respaldo o servicio de almacenamiento en la nube.

**Prioridad:** Alta (Crítica)

### RNF-26: Capacidad de Restauración

**Descripción:** El sistema debe permitir restaurar la base de datos a partir de una copia de seguridad en un tiempo máximo de 2 horas.

**Justificación:** En caso de fallo crítico, el sistema debe poder recuperarse rápidamente para minimizar el tiempo de inactividad.

**Métrica de Verificación:** RTO (Recovery Time Objective) = 2 horas

**Prioridad:** Alta

### RNF-27: Mantenimiento Programado

**Descripción:** El sistema debe permitir ventanas de mantenimiento programado mensuales de hasta 2 horas de duración, durante las cuales puede no estar disponible.

**Justificación:** Permite realizar actualizaciones de software, parches de seguridad y optimizaciones sin afectar significativamente la operación.

**Implementación:** Notificación previa a los usuarios con al menos 48 horas de anticipación.

**Prioridad:** Media

### RNF-28: Monitoreo y Alertas

**Descripción:** El sistema debe incluir mecanismos de monitoreo que alerten a los administradores en caso de:
- Caída del servidor o servicio
- Uso excesivo de recursos (CPU > 90%, memoria > 85%, disco > 90%)
- Errores críticos en la aplicación
- Intentos de acceso no autorizado

**Justificación:** Permite detectar y resolver problemas antes de que afecten significativamente a los usuarios.

**Prioridad:** Media

---

## 5.6. Requerimientos de Idioma e Internacionalización

### RNF-29: Idioma del Sistema

**Descripción:** El sistema debe operar completamente en idioma español, incluyendo todas las interfaces de usuario, mensajes de error, notificaciones y documentación.

**Prioridad:** Alta

### RNF-30: Preparación para Internacionalización

**Descripción:** El código del sistema debe estar estructurado de manera que facilite la traducción a otros idiomas en versiones futuras, separando los textos de la interfaz de la lógica de la aplicación.

**Implementación:** Uso de archivos de recursos o diccionarios de traducción (i18n).

**Prioridad:** Baja

---

## Resumen de Requerimientos No Funcionales

| Categoría | Cantidad | IDs |
|-----------|----------|-----|
| Rendimiento | 5 | RNF-01 a RNF-05 |
| Seguridad | 7 | RNF-06 a RNF-12 |
| Atributos de Calidad | 7 | RNF-13 a RNF-19 |
| Cumplimiento Normativo | 5 | RNF-20 a RNF-24 |
| Mantenimiento y Respaldo | 4 | RNF-25 a RNF-28 |
| Idioma | 2 | RNF-29 a RNF-30 |

**Total de Requerimientos No Funcionales:** 30 (RNF-01 a RNF-30)

---

**[⬅️ Anterior: 4. Características del Sistema](4-Caracteristicas-del-Sistema)** | **[Volver al Índice](Home)**

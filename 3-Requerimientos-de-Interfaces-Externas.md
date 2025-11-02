# 3. Requerimientos de Interfaces Externas

## 3.1. Interfaces de Usuario

El sistema proporciona interfaces de usuario diseñadas para ser intuitivas, accesibles y eficientes. Todas las interfaces son responsive, adaptándose automáticamente a diferentes tamaños de pantalla, desde dispositivos móviles pequeños (320px) hasta monitores de escritorio de alta resolución (4K).

### Style Tile - Guía de Estilo Visual

El siguiente Style Tile define la identidad visual del sistema, incluyendo la paleta de colores, tipografías, estilos de botones y elementos de interfaz que se utilizarán de manera consistente en toda la aplicación:

<img width="1536" height="1024" alt="style_tile (1)" src="https://github.com/user-attachments/assets/dfbaefec-5895-48b4-987c-df0dbab0ad71" />


_Instrucciones para insertar el Style Tile:_
1. _Haz clic en "Edit" en esta página_
2. _Arrastra y suelta la imagen del Style Tile directamente en el editor_
3. _La imagen se subirá automáticamente y aparecerá en formato `![nombre](url)`_
4. _Guarda la página_

### Elementos de la Interfaz de Usuario

El sistema implementa los siguientes elementos de interfaz estandarizados:

**Paleta de Colores:**
- **Color Primario:** Utilizado para botones principales, encabezados y elementos de navegación destacados.
- **Color Secundario:** Utilizado para botones secundarios, enlaces y elementos de soporte.
- **Color de Acento:** Utilizado para notificaciones, alertas y llamadas a la acción.
- **Colores de Estado:** Verde para estados positivos (reclamo resuelto), amarillo para estados en proceso, rojo para estados críticos o rechazados, gris para estados inactivos.
- **Colores de Fondo:** Blanco o gris muy claro para fondos principales, gris medio para secciones diferenciadas.
- **Colores de Texto:** Negro o gris oscuro para texto principal, gris medio para texto secundario.

**Tipografía:**
- **Fuente Principal:** Fuente sans-serif moderna y legible (por ejemplo, Roboto, Open Sans, o Inter) para todo el contenido del sistema.
- **Tamaños de Fuente:** Títulos principales (24-32px), subtítulos (18-20px), texto de cuerpo (14-16px), texto pequeño (12px).
- **Peso de Fuente:** Regular (400) para texto normal, Semi-bold (600) para subtítulos, Bold (700) para títulos y énfasis.

**Botones:**
- **Botón Primario:** Fondo de color primario, texto blanco, bordes redondeados, efecto hover con cambio de opacidad o tono.
- **Botón Secundario:** Fondo transparente o color secundario, borde visible, texto del color primario.
- **Botón de Acción Crítica:** Color rojo o naranja para acciones destructivas (eliminar, rechazar).
- **Tamaño:** Altura mínima de 40px para facilitar el clic en dispositivos táctiles.

**Campos de Formulario:**
- **Campos de Texto:** Bordes sutiles, padding interno adecuado, etiquetas claras encima o dentro del campo.
- **Campos Requeridos:** Indicados con asterisco (*) y mensaje de validación en caso de error.
- **Validación:** Mensajes de error en color rojo debajo del campo correspondiente, mensajes de éxito en verde.
- **Campos de Archivo:** Área de arrastrar y soltar con indicación visual clara, lista de archivos adjuntos con opción de eliminar.

**Iconografía:**
- **Estilo:** Iconos de línea (outline) o sólidos, consistentes en todo el sistema.
- **Tamaño:** 20-24px para iconos en botones, 16-18px para iconos en texto.
- **Uso:** Iconos para acciones comunes (guardar, editar, eliminar, descargar, adjuntar, buscar).

**Tarjetas y Contenedores:**
- **Tarjetas:** Fondo blanco, sombra sutil, bordes redondeados, padding interno de 16-24px.
- **Listas:** Separadores sutiles entre elementos, hover con cambio de fondo.

### Pantallas Principales del Sistema

El sistema incluye las siguientes pantallas principales, cada una con su wireframe correspondiente documentado en los Issues de GitHub:

**Para Clientes:**
1. **Pantalla de Registro de Reclamo:** Formulario con campos para información personal, descripción del reclamo, selección de categoría y área de adjuntar evidencias.
2. **Pantalla de Confirmación:** Muestra el número de reclamo generado y las instrucciones para el seguimiento.
3. **Panel de Seguimiento:** Lista de todos los reclamos del usuario con su estado actual, fecha de registro y última actualización.
4. **Detalle de Reclamo:** Vista completa de un reclamo específico con todo su historial de cambios.
5. **Consulta por Número:** Formulario simple para ingresar un número de reclamo y ver su estado sin autenticarse.

**Para Agentes de Soporte:**
1. **Panel de Trabajo:** Lista de reclamos asignados con filtros por estado, prioridad y fecha.
2. **Validación de Reclamos:** Pantalla para revisar reclamos nuevos y aprobarlos o rechazarlos.
3. **Detalle y Gestión de Reclamo:** Vista completa con opciones para actualizar estado, agregar comentarios internos y reasignar.
4. **Generación de Reportes:** Formulario con filtros para generar reportes personalizados.

**Para Administradores:**
1. **Dashboard Principal:** Resumen con métricas clave (reclamos totales, pendientes, resueltos, tiempo promedio de respuesta).
2. **Gestión de Usuarios:** Tabla con lista de usuarios, opciones para crear, editar y eliminar.
3. **Gestión de Roles y Permisos:** Interfaz para asignar roles a usuarios.
4. **Reportes Avanzados:** Gráficos y tablas con análisis detallado de tendencias y rendimiento.
5. **Configuración del Sistema:** Pantallas para configurar parámetros generales, categorías de reclamos y estados.

### Estándares de Usabilidad

Las interfaces de usuario deben cumplir con los siguientes estándares:

**Consistencia:** Todos los elementos de interfaz (botones, campos, colores, tipografía) deben ser consistentes en todas las pantallas del sistema.

**Retroalimentación Visual:** Cada acción del usuario debe tener una retroalimentación clara (cambio de color en hover, spinner de carga, mensaje de confirmación).

**Prevención de Errores:** El sistema debe validar los datos en tiempo real y prevenir errores comunes (por ejemplo, no permitir enviar un formulario incompleto).

**Mensajes Claros:** Todos los mensajes de error, confirmación y ayuda deben estar en lenguaje sencillo y orientado al usuario.

**Accesibilidad:** Contraste de color mínimo de 4.5:1 para texto normal y 3:1 para texto grande, navegación completa por teclado, etiquetas descriptivas para lectores de pantalla.

## 3.2. Interfaces de Hardware

El sistema es una aplicación web que no requiere interfaces de hardware especializadas. Opera completamente a través de navegadores web estándar en dispositivos de propósito general:

**Dispositivos Cliente:** Computadores de escritorio, laptops, tablets y smartphones con capacidad para ejecutar navegadores web modernos.

**Dispositivos de Entrada:** Teclado y mouse para computadores de escritorio/laptops, pantalla táctil para tablets y smartphones.

**Dispositivos de Salida:** Pantalla con resolución mínima de 320x568 píxeles (iPhone SE) hasta resoluciones 4K.

**Servidor:** El sistema se despliega en servidores estándar (físicos o virtuales) con las siguientes características mínimas recomendadas:
- Procesador: 2 CPU cores
- Memoria RAM: 4 GB (8 GB recomendado para 100+ usuarios)
- Almacenamiento: 50 GB SSD (escalable según volumen de evidencias adjuntas)
- Red: Conexión de red con ancho de banda mínimo de 100 Mbps

No se requieren dispositivos de hardware especializados como lectores de tarjetas, escáneres biométricos o dispositivos de captura de datos específicos.

## 3.3. Interfaces de Software

El sistema interactúa con los siguientes componentes de software:

### Sistema Operativo del Servidor

**Linux (Ubuntu Server 20.04+)** o **Windows Server 2019+:** El sistema debe ser compatible con ambos sistemas operativos. Se recomienda Linux por su estabilidad y menores costos de licenciamiento.

### Base de Datos

**PostgreSQL 12+** o **MySQL 8.0+:** El sistema se conecta a la base de datos mediante un ORM (Object-Relational Mapping) como SQLAlchemy (Python), lo que permite abstraer las diferencias entre motores de base de datos.

**Protocolo de Conexión:** TCP/IP en puerto estándar (5432 para PostgreSQL, 3306 para MySQL).

**Autenticación:** Usuario y contraseña cifrados, conexión preferiblemente mediante SSL/TLS.

**Operaciones:** El sistema realiza operaciones CRUD (Create, Read, Update, Delete) sobre las siguientes tablas principales: usuarios, reclamos, evidencias, categorías, estados, historial_acciones.

### Servidor SMTP

**Protocolo:** SMTP (Simple Mail Transfer Protocol) para envío de correos electrónicos.

**Puerto:** 587 (STARTTLS) o 465 (SSL/TLS).

**Autenticación:** Usuario y contraseña del servidor de correo.

**Servicios Compatibles:** Gmail SMTP, SendGrid, Mailgun, Amazon SES, servidor SMTP corporativo.

**Datos Intercambiados:** El sistema envía correos electrónicos con información de reclamos (número, estado, actualizaciones) a las direcciones de correo de los usuarios.

### Servidor Web

**Nginx** o **Apache:** Servidor web que actúa como proxy inverso y sirve archivos estáticos (CSS, JavaScript, imágenes).

**Protocolo:** HTTP/HTTPS (se requiere HTTPS para producción).

**Puerto:** 80 (HTTP) y 443 (HTTPS).

### Framework de Aplicación

**Flask** o **Django (Python):** Framework web que proporciona la estructura de la aplicación, enrutamiento, manejo de sesiones y plantillas.

**Librerías Adicionales:** bcrypt (cifrado de contraseñas), Pillow (procesamiento de imágenes), reportlab o WeasyPrint (generación de PDFs), openpyxl (generación de Excel).

### Navegadores Web (Cliente)

El sistema debe ser compatible con las versiones recientes (últimas dos versiones estables) de:
- Google Chrome
- Mozilla Firefox
- Safari
- Microsoft Edge
- Opera

**Tecnologías Web:** HTML5, CSS3, JavaScript (ES6+).

**APIs del Navegador:** LocalStorage para almacenamiento temporal, Fetch API o XMLHttpRequest para comunicación con el servidor, File API para manejo de archivos adjuntos.

### Integración Futura (Fase 2)

El sistema está diseñado para permitir integración futura con:

**Sistema de Gestión de Usuarios Institucional:** Mediante API REST para sincronización de usuarios y autenticación centralizada (SSO - Single Sign-On).

**Sistema de Correo Corporativo:** Integración directa con servidor Exchange o similar para envío de notificaciones desde cuentas corporativas.

**Formato de Integración:** APIs REST con intercambio de datos en formato JSON, autenticación mediante tokens (OAuth 2.0 o JWT).

## 3.4. Interfaces de Comunicación

El sistema utiliza las siguientes interfaces de comunicación:

### Protocolo HTTP/HTTPS

**Descripción:** El sistema utiliza el protocolo HTTP/HTTPS para toda la comunicación entre el cliente (navegador) y el servidor.

**Puerto:** 80 para HTTP (solo en desarrollo), 443 para HTTPS (obligatorio en producción).

**Seguridad:** En producción, todas las comunicaciones deben realizarse mediante HTTPS con certificado SSL/TLS válido para cifrar los datos en tránsito.

**Métodos HTTP:** El sistema utiliza los métodos estándar REST:
- GET: Para consultar datos (listar reclamos, obtener detalle de reclamo)
- POST: Para crear nuevos recursos (registrar reclamo, crear usuario)
- PUT/PATCH: Para actualizar recursos existentes (actualizar estado de reclamo)
- DELETE: Para eliminar recursos (eliminar usuario, eliminar evidencia)

### Formato de Datos

**JSON (JavaScript Object Notation):** Formato principal para el intercambio de datos entre el cliente y el servidor en las peticiones AJAX/Fetch.

**Ejemplo de Petición (Registro de Reclamo):**
```json
{
  "nombre": "Juan Pérez",
  "documento": "12345678",
  "correo": "juan.perez@example.com",
  "descripcion": "El producto llegó defectuoso",
  "categoria": "tecnico",
  "evidencias": ["archivo1.pdf", "imagen1.jpg"]
}

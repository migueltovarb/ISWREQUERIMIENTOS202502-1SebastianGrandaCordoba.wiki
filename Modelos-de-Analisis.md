# Apéndice B: Modelos de Análisis

Este apéndice presenta los modelos de análisis utilizados para comprender, diseñar y documentar el Sistema de Registro y Seguimiento de Reclamos. Estos modelos proporcionan diferentes perspectivas del sistema y facilitan la comunicación entre stakeholders técnicos y no técnicos.

---

## 1. Diagrama de Arquitectura del Sistema

### 1.1 Descripción

El diagrama de arquitectura muestra la estructura de alto nivel del sistema, incluyendo sus componentes principales, capas y flujo de datos entre ellos.

### 1.2 Componentes Principales

**Capa de Presentación (Frontend)**
- Interfaz web responsive
- Formularios de registro de reclamos
- Paneles de usuario (Cliente, Agente, Administrador)
- Dashboards y reportes visuales

**Capa de Lógica de Negocio (Backend)**
- API RESTful
- Controladores de reclamos
- Gestión de usuarios y autenticación
- Motor de notificaciones
- Generador de reportes
- Sistema de validación

**Capa de Datos**
- Base de datos relacional (PostgreSQL/MySQL)
- Almacenamiento de archivos (evidencias)
- Logs de auditoría

**Servicios Externos**
- Servicio de correo electrónico (SMTP)
- Sistema de almacenamiento en la nube (opcional)

### 1.3 Flujo de Datos

```
Usuario → Frontend → API Backend → Base de Datos
                  ↓
            Notificaciones → Servicio Email
```

### 1.4 Tecnologías Propuestas

| Capa | Tecnología |
|------|------------|
| Frontend | HTML5, CSS3, JavaScript (React/Vue.js) |
| Backend | Python (Flask/Django) o Node.js |
| Base de Datos | PostgreSQL o MySQL |
| Servidor Web | Nginx o Apache |
| Autenticación | JWT (JSON Web Tokens) |
| Email | SMTP (Gmail, SendGrid) |

---

## 2. Diagrama de Casos de Uso

### 2.1 Descripción

Los casos de uso identifican las interacciones principales entre los actores (usuarios) y el sistema, mostrando qué puede hacer cada tipo de usuario.

### 2.2 Actores del Sistema

1. **Cliente**
2. **Agente de Soporte**
3. **Administrador**
4. **Sistema (Actor secundario)** - Para acciones automáticas

### 2.3 Casos de Uso por Actor

#### Cliente
- CU-01: Registrar reclamo identificado
- CU-02: Registrar reclamo anónimo
- CU-03: Adjuntar evidencias al reclamo
- CU-04: Consultar estado de reclamo por número
- CU-05: Ver panel de mis reclamos
- CU-06: Ver detalle de un reclamo
- CU-07: Filtrar y buscar mis reclamos
- CU-08: Configurar preferencias de notificaciones

#### Agente de Soporte
- CU-09: Validar reclamos pendientes
- CU-10: Aprobar reclamo
- CU-11: Rechazar reclamo con motivo
- CU-12: Asignar reclamo a agente
- CU-13: Reasignar reclamo
- CU-14: Actualizar estado de reclamo
- CU-15: Agregar comentarios a reclamo
- CU-16: Buscar y filtrar reclamos
- CU-17: Ver carga de trabajo de agentes

#### Administrador
- CU-18: Crear nuevo usuario
- CU-19: Editar información de usuario
- CU-20: Asignar roles y permisos
- CU-21: Activar/Desactivar usuarios
- CU-22: Ver dashboard de estadísticas
- CU-23: Generar reportes por criterios
- CU-24: Exportar reportes (PDF, Excel, CSV)
- CU-25: Ver métricas y KPIs
- CU-26: Ver trazabilidad completa
- CU-27: Exportar logs de auditoría

#### Sistema (Automático)
- CU-28: Generar número único de reclamo
- CU-29: Enviar notificación por email
- CU-30: Registrar acción en log de auditoría
- CU-31: Calcular métricas y estadísticas

---

## 3. Diagrama de Flujo del Proceso de Reclamo

### 3.1 Descripción

Este diagrama muestra el ciclo de vida completo de un reclamo desde su registro hasta su cierre o rechazo.

### 3.2 Estados del Reclamo

1. **Pendiente de Validación** (Estado inicial)
2. **Activo** (Aprobado, esperando asignación o en proceso)
3. **En Proceso** (Siendo atendido por un agente)
4. **Cerrado** (Resuelto satisfactoriamente)
5. **Rechazado** (No cumple criterios de validación)

### 3.3 Flujo Principal

```
[Cliente registra reclamo]
        ↓
[Sistema genera número único]
        ↓
[Estado: Pendiente de Validación]
        ↓
[Agente revisa reclamo]
        ↓
    ¿Válido?
    ↙     ↘
  SÍ       NO
   ↓        ↓
[Activo] [Rechazado]
   ↓        ↓
[Asignar] [Fin]
   ↓
[En Proceso]
   ↓
[Resolver]
   ↓
[Cerrado]
   ↓
[Fin]
```

### 3.4 Transiciones de Estado Permitidas

| Estado Origen | Estado Destino | Actor Autorizado |
|---------------|----------------|------------------|
| Pendiente de Validación | Activo | Agente, Administrador |
| Pendiente de Validación | Rechazado | Agente, Administrador |
| Activo | En Proceso | Agente, Administrador |
| Activo | Rechazado | Administrador |
| En Proceso | Cerrado | Agente, Administrador |
| En Proceso | Activo | Agente, Administrador |

---

## 4. Modelo Entidad-Relación (ER)

### 4.1 Descripción

El modelo ER representa la estructura de la base de datos, mostrando las entidades principales y sus relaciones.

### 4.2 Entidades Principales

#### Usuario
- **Atributos:**
  - id_usuario (PK)
  - nombre
  - email (único)
  - contraseña (hash)
  - rol (Cliente, Agente, Administrador)
  - estado (Activo, Inactivo)
  - fecha_creacion
  - fecha_ultima_modificacion

#### Reclamo
- **Atributos:**
  - id_reclamo (PK)
  - numero_reclamo (único, formato: REC-YYYY-XXXXX)
  - id_cliente (FK → Usuario) [nullable para anónimos]
  - descripcion
  - categoria (Técnico, Administrativo, Servicio)
  - estado (Pendiente, Activo, En Proceso, Cerrado, Rechazado)
  - es_anonimo (boolean)
  - fecha_registro
  - fecha_ultima_actualizacion
  - id_agente_asignado (FK → Usuario) [nullable]

#### Evidencia
- **Atributos:**
  - id_evidencia (PK)
  - id_reclamo (FK → Reclamo)
  - nombre_archivo
  - ruta_archivo
  - tipo_archivo (PDF, JPG, PNG)
  - tamaño_bytes
  - fecha_subida

#### Comentario
- **Atributos:**
  - id_comentario (PK)
  - id_reclamo (FK → Reclamo)
  - id_usuario (FK → Usuario)
  - texto_comentario
  - es_visible_cliente (boolean)
  - fecha_creacion

#### Historial
- **Atributos:**
  - id_historial (PK)
  - id_reclamo (FK → Reclamo)
  - id_usuario (FK → Usuario)
  - accion (Creado, Aprobado, Rechazado, Asignado, Actualizado, Cerrado)
  - estado_anterior
  - estado_nuevo
  - descripcion_cambio
  - fecha_accion

#### Notificacion
- **Atributos:**
  - id_notificacion (PK)
  - id_usuario (FK → Usuario)
  - id_reclamo (FK → Reclamo)
  - tipo (Email, Interna)
  - asunto
  - mensaje
  - leida (boolean)
  - fecha_envio

#### Log_Auditoria
- **Atributos:**
  - id_log (PK)
  - id_usuario (FK → Usuario)
  - accion
  - tabla_afectada
  - id_registro_afectado
  - datos_anteriores (JSON)
  - datos_nuevos (JSON)
  - ip_origen
  - fecha_hora

### 4.3 Relaciones

- **Usuario (1) ↔ (N) Reclamo** - Un cliente puede registrar múltiples reclamos
- **Usuario (1) ↔ (N) Reclamo (asignado)** - Un agente puede tener múltiples reclamos asignados
- **Reclamo (1) ↔ (N) Evidencia** - Un reclamo puede tener múltiples evidencias
- **Reclamo (1) ↔ (N) Comentario** - Un reclamo puede tener múltiples comentarios
- **Usuario (1) ↔ (N) Comentario** - Un usuario puede crear múltiples comentarios
- **Reclamo (1) ↔ (N) Historial** - Un reclamo tiene múltiples registros de historial
- **Usuario (1) ↔ (N) Historial** - Un usuario genera múltiples registros de historial
- **Usuario (1) ↔ (N) Notificacion** - Un usuario puede recibir múltiples notificaciones
- **Reclamo (1) ↔ (N) Notificacion** - Un reclamo puede generar múltiples notificaciones
- **Usuario (1) ↔ (N) Log_Auditoria** - Un usuario genera múltiples logs de auditoría

---

## 5. Diagrama de Secuencia: Registro de Reclamo

### 5.1 Descripción

Muestra la secuencia temporal de interacciones entre objetos durante el proceso de registro de un reclamo identificado.

### 5.2 Secuencia de Pasos

```
Cliente → Frontend: Completa formulario de registro
Frontend → Frontend: Valida datos del formulario
Frontend → API Backend: POST /api/reclamos
API Backend → Validador: Valida datos
Validador → API Backend: Datos válidos
API Backend → Base de Datos: INSERT reclamo
Base de Datos → API Backend: ID del reclamo
API Backend → Generador Número: Genera número único
Generador Número → API Backend: REC-2025-00123
API Backend → Base de Datos: UPDATE número_reclamo
API Backend → Motor Notificaciones: Enviar email confirmación
Motor Notificaciones → Servicio Email: Enviar email
Servicio Email → Cliente: Email de confirmación
API Backend → Log Auditoría: Registrar acción
API Backend → Frontend: Respuesta (número de reclamo)
Frontend → Cliente: Muestra confirmación con número
```

---

## 6. Matriz de Trazabilidad

### 6.1 Descripción

La matriz de trazabilidad vincula los requerimientos funcionales con los casos de uso, historias de usuario e issues de GitHub.

### 6.2 Ejemplo de Matriz

| RF | Descripción | Caso de Uso | Historia de Usuario | Issue GitHub | Prioridad |
|----|-------------|-------------|---------------------|--------------|-----------|
| RF-01 | Formulario de registro identificado | CU-01 | Como cliente, quiero registrar un reclamo con mi información personal | #1 | Alta |
| RF-02 | Adjuntar evidencias | CU-03 | Como cliente, quiero adjuntar evidencias para respaldar mi reclamo | #2 | Media |
| RF-03 | Generación de número único | CU-28 | Como sistema, debo generar un número único para cada reclamo | #3 | Alta |
| RF-07 | Panel de seguimiento | CU-05 | Como cliente, quiero ver todos mis reclamos en un panel | #7 | Alta |
| RF-11 | Validación de reclamos | CU-09 | Como agente, quiero validar reclamos pendientes | #11 | Alta |
| RF-16 | Crear usuarios | CU-18 | Como administrador, quiero crear nuevos usuarios | #16 | Alta |

---

## 7. Modelo de Roles y Permisos

### 7.1 Descripción

Define qué acciones puede realizar cada rol en el sistema mediante una matriz de permisos.

### 7.2 Matriz de Permisos

| Funcionalidad | Cliente | Agente | Admin |
|---------------|---------|--------|-------|
| Registrar reclamo | ✅ | ❌ | ❌ |
| Ver mis reclamos | ✅ | ❌ | ❌ |
| Ver todos los reclamos | ❌ | ✅ | ✅ |
| Validar reclamos | ❌ | ✅ | ✅ |
| Asignar reclamos | ❌ | ⚠️ | ✅ |
| Actualizar estado | ❌ | ✅ | ✅ |
| Agregar comentarios | ⚠️ | ✅ | ✅ |
| Crear usuarios | ❌ | ❌ | ✅ |
| Editar usuarios | ❌ | ❌ | ✅ |
| Eliminar usuarios | ❌ | ❌ | ✅ |
| Ver reportes | ❌ | ⚠️ | ✅ |
| Exportar reportes | ❌ | ❌ | ✅ |
| Ver trazabilidad | ❌ | ❌ | ✅ |
| Configurar sistema | ❌ | ❌ | ✅ |

**Leyenda:**
- ✅ = Acceso completo
- ⚠️ = Acceso limitado o parcial
- ❌ = Sin acceso

---

## 8. Modelo de Métricas y KPIs

### 8.1 Descripción

Define los indicadores clave de rendimiento utilizados para evaluar el desempeño del sistema.

### 8.2 KPIs Principales

#### Operacionales

**Tiempo Promedio de Validación**
- **Definición:** Tiempo transcurrido desde el registro hasta la validación (aprobación/rechazo)
- **Fórmula:** Σ(fecha_validación - fecha_registro) / total_reclamos_validados
- **Meta:** ≤ 24 horas
- **Frecuencia de medición:** Diaria

**Tiempo Promedio de Resolución**
- **Definición:** Tiempo desde la aprobación hasta el cierre del reclamo
- **Fórmula:** Σ(fecha_cierre - fecha_aprobacion) / total_reclamos_cerrados
- **Meta:** ≤ 5 días hábiles
- **Frecuencia de medición:** Semanal

**Tasa de Aprobación**
- **Definición:** Porcentaje de reclamos aprobados vs. rechazados
- **Fórmula:** (reclamos_aprobados / total_reclamos_validados) × 100
- **Meta:** ≥ 85%
- **Frecuencia de medición:** Mensual

**Carga de Trabajo por Agente**
- **Definición:** Número promedio de reclamos activos asignados por agente
- **Fórmula:** total_reclamos_activos / total_agentes_activos
- **Meta:** ≤ 15 reclamos por agente
- **Frecuencia de medición:** Diaria

#### Satisfacción

**Tasa de Reclamos Cerrados**
- **Definición:** Porcentaje de reclamos cerrados vs. total de reclamos
- **Fórmula:** (reclamos_cerrados / total_reclamos) × 100
- **Meta:** ≥ 90%
- **Frecuencia de medición:** Mensual

**Reclamos por Categoría**
- **Definición:** Distribución de reclamos según categoría
- **Propósito:** Identificar áreas problemáticas
- **Frecuencia de medición:** Mensual

#### Técnicos

**Disponibilidad del Sistema**
- **Definición:** Porcentaje de tiempo que el sistema está operativo
- **Fórmula:** (tiempo_operativo / tiempo_total) × 100
- **Meta:** ≥ 99.5%
- **Frecuencia de medición:** Continua

**Tiempo de Respuesta Promedio**
- **Definición:** Tiempo que tarda el sistema en responder a una solicitud
- **Meta:** ≤ 2 segundos
- **Frecuencia de medición:** Continua

---

## 9. Modelo de Seguridad

### 9.1 Capas de Seguridad

**Autenticación**
- Credenciales (usuario/contraseña)
- Hash de contraseñas (bcrypt, Argon2)
- Tokens de sesión (JWT)
- Expiración automática de sesiones

**Autorización**
- Control de acceso basado en roles (RBAC)
- Verificación de permisos en cada operación
- Principio de mínimo privilegio

**Protección de Datos**
- Encriptación de datos sensibles en tránsito (HTTPS/TLS)
- Encriptación de contraseñas en reposo
- Cumplimiento de Ley de Habeas Data

**Auditoría**
- Registro de todas las acciones críticas
- Logs inmutables
- Trazabilidad completa de cambios

**Validación de Entrada**
- Sanitización de datos
- Prevención de inyección SQL
- Prevención de XSS (Cross-Site Scripting)
- Validación de tipos y formatos

---

## 10. Conclusiones

Los modelos de análisis presentados en este apéndice proporcionan una visión completa y estructurada del Sistema de Registro y Seguimiento de Reclamos. Estos modelos sirven como:

1. **Herramienta de comunicación** entre stakeholders técnicos y no técnicos
2. **Guía de implementación** para el equipo de desarrollo
3. **Base para validación** de requerimientos y diseño
4. **Referencia para mantenimiento** y evolución futura del sistema

Se recomienda mantener estos modelos actualizados conforme el sistema evolucione y se agreguen nuevas funcionalidades.

---

**Última actualización:** Noviembre 2025  
**Versión:** 1.0  
**Proyecto:** Sistema de Registro y Seguimiento de Reclamos

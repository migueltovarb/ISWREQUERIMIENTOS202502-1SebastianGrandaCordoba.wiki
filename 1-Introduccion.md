# 1. Introducción

## 1.1. Propósito

Este documento de Especificación de Requerimientos de Software (SRS) tiene como propósito definir de manera clara, completa y precisa todos los requerimientos funcionales y no funcionales del Sistema de Registro y Seguimiento de Reclamos. El documento está dirigido a desarrolladores, diseñadores, evaluadores, gestores de proyecto y cualquier otra parte interesada que necesite comprender las capacidades, restricciones y comportamiento esperado del sistema.

El sistema que se especifica en este documento es una plataforma web diseñada para centralizar y optimizar la gestión de reclamos de clientes o usuarios, permitiendo el registro, seguimiento, validación y resolución de casos de manera eficiente y transparente. Este SRS servirá como base contractual entre el equipo de desarrollo y los stakeholders, asegurando que todas las partes tengan una comprensión común de lo que el sistema debe hacer y cómo debe comportarse.

## 1.2. Convenciones del Documento

Este documento sigue el estándar IEEE 830-1998 para la especificación de requerimientos de software. A lo largo del documento se utilizan las siguientes convenciones tipográficas y de priorización:

**Convenciones Tipográficas:**
- Los **términos técnicos** y conceptos clave aparecen en **negrita** la primera vez que se mencionan.
- Los `nombres de variables, funciones o elementos de código` aparecen en formato de código.
- Las referencias a otras secciones del documento aparecen como enlaces navegables.

**Niveles de Prioridad:**
Cada requerimiento funcional se clasifica según su nivel de prioridad:
- **Alta:** Requerimiento crítico para el funcionamiento básico del sistema. Debe implementarse en la primera versión.
- **Media:** Requerimiento importante que mejora significativamente la funcionalidad del sistema. Debe implementarse en versiones tempranas.
- **Baja:** Requerimiento deseable que puede implementarse en versiones posteriores sin afectar la funcionalidad principal.

**Identificadores de Requerimientos:**
- **RF-XX:** Requerimiento Funcional (donde XX es el número secuencial del 01 al 27)
- **RNF-XX:** Requerimiento No Funcional (donde XX es el número secuencial del 01 al 30)

## 1.3. Audiencia y Sugerencias de Lectura

Este documento está diseñado para ser consultado por diferentes audiencias, cada una con necesidades específicas de información:

**Desarrolladores de Software:**
Se recomienda leer el documento completo, prestando especial atención a las secciones 3 (Requerimientos de Interfaces Externas), 4 (Características del Sistema) y 5 (Otros Requerimientos No Funcionales). Estas secciones proporcionan los detalles técnicos necesarios para la implementación.

**Diseñadores de Interfaz de Usuario:**
Se recomienda enfocarse en las secciones 2.3 (Clases de Usuarios), 3.1 (Interfaces de Usuario) y revisar los wireframes adjuntos en los Issues de GitHub vinculados en la sección 4.

**Evaluadores y Testers:**
Se recomienda revisar la sección 4 (Características del Sistema) para comprender los criterios de aceptación de cada funcionalidad, así como la sección 5 para los requerimientos de rendimiento y seguridad que deben verificarse.

**Gestores de Proyecto:**
Se recomienda comenzar con las secciones 1 (Introducción) y 2 (Descripción General) para obtener una visión de alto nivel del sistema, y luego revisar la sección 4 para comprender el alcance funcional y las prioridades.

**Stakeholders y Clientes:**
Se recomienda leer las secciones 1.4 (Alcance del Producto) y 2 (Descripción General) para comprender qué hará el sistema y cómo beneficiará a los usuarios finales.

## 1.4. Alcance del Producto

El **Sistema de Registro y Seguimiento de Reclamos** es una plataforma web diseñada para gestionar el ciclo de vida completo de los reclamos presentados por clientes o usuarios de una organización. El sistema abarca desde el registro inicial del reclamo hasta su resolución final, proporcionando transparencia, trazabilidad y eficiencia en todo el proceso.

**Cobertura Funcional:**

El sistema implementa **27 requerimientos funcionales** organizados en **7 módulos principales**:

1. **Registro de Reclamos** (6 requerimientos): Permite a los usuarios registrar reclamos de forma identificada o anónima, adjuntar evidencias y recibir confirmación.

2. **Seguimiento de Reclamos** (4 requerimientos): Proporciona herramientas para consultar y monitorear el estado de los reclamos mediante panel autenticado o consulta pública.

3. **Validación y Gestión de Reclamos** (5 requerimientos): Permite a los agentes validar, aprobar, rechazar, asignar y actualizar el estado de los reclamos.

4. **Gestión de Usuarios** (4 requerimientos): Facilita la administración de cuentas de usuario con diferentes roles y permisos.

5. **Notificaciones** (3 requerimientos): Mantiene a los usuarios informados mediante notificaciones por correo electrónico y alertas internas.

6. **Reportes y Estadísticas** (4 requerimientos): Genera reportes administrativos, métricas en tiempo real y permite exportar datos.

7. **Trazabilidad y Auditoría** (1 requerimiento): Registra un historial completo de todas las acciones realizadas sobre cada reclamo.

Adicionalmente, el sistema cumple con **30 requerimientos no funcionales** que abarcan aspectos de rendimiento, seguridad, usabilidad, cumplimiento normativo y mantenimiento.

**Objetivos Principales:**

El sistema tiene como objetivo principal mejorar la experiencia del cliente al presentar y dar seguimiento a sus reclamos, mientras optimiza el trabajo del equipo de soporte encargado de atenderlos. Específicamente, el sistema busca:

- Centralizar todos los reclamos en una única plataforma accesible vía web desde cualquier dispositivo.
- Reducir los tiempos de respuesta mediante un flujo de trabajo estructurado y automatizado.
- Proporcionar transparencia total al cliente sobre el estado de su reclamo en todo momento.
- Facilitar la asignación, priorización y seguimiento de reclamos por parte del equipo de soporte.
- Generar información estadística y reportes que permitan identificar patrones y áreas de mejora.
- Garantizar el cumplimiento de normativas de protección de datos personales (Ley de Habeas Data).

**Beneficios Esperados:**

Para los **clientes o usuarios**, el sistema ofrece:
- Un canal simple y accesible para registrar reclamos en cualquier momento.
- La posibilidad de adjuntar evidencias (documentos, imágenes) que respalden su reclamo.
- Seguimiento en tiempo real del estado de su caso mediante un panel personalizado o un número de reclamo.
- Notificaciones automáticas por correo electrónico cuando haya actualizaciones en su reclamo.
- Opción de registrar reclamos de forma anónima si así lo prefieren.

Para el **equipo de soporte y administración**, el sistema ofrece:
- Un panel centralizado para visualizar, filtrar y gestionar todos los reclamos.
- Flujo de validación que asegura que solo reclamos legítimos sean procesados.
- Asignación automática o manual de reclamos a agentes específicos.
- Herramientas de generación de reportes por tipo, tiempo de respuesta, responsable y estado.
- Trazabilidad completa de todas las acciones realizadas sobre cada reclamo para auditoría.

**Relación con Objetivos Organizacionales:**

Este sistema se alinea con los objetivos estratégicos de la organización al mejorar la calidad del servicio al cliente, fortalecer la confianza y credibilidad institucional, y proporcionar datos valiosos para la toma de decisiones basada en evidencia. Al centralizar y automatizar la gestión de reclamos, la organización puede demostrar su compromiso con la satisfacción del cliente y la mejora continua.

## 1.5. Referencias

Este documento se basa en los siguientes estándares, normativas y documentos de referencia:

- **IEEE Std 830-1998:** IEEE Recommended Practice for Software Requirements Specifications. Institute of Electrical and Electronics Engineers, 1998.

- **Ley de Habeas Data:** Normativa nacional sobre protección de datos personales y privacidad. El sistema debe cumplir con los principios de finalidad, necesidad, veracidad, transparencia, acceso y seguridad establecidos en esta ley.

- **Análisis de Requerimientos del Usuario:** Documento de levantamiento de requerimientos basado en 17 preguntas clave respondidas por los stakeholders del proyecto (disponible en el repositorio del proyecto).

- **Template SRS:** Plantilla estándar de Especificación de Requerimientos de Software utilizada como base estructural para este documento.

- **Repositorio del Proyecto en GitHub:** https://github.com/migueltoyarb/ISWREQUERIMIENTOS202502-1SebastianGrandaCordoba

- **Wiki del Proyecto:** Documentación completa y actualizada del proyecto, incluyendo diagramas, wireframes y modelos de análisis.

---

**[⬅️ Volver al Índice](Home)** | **[Siguiente: 2. Descripción General ➡️](2-Descripcion-General)**

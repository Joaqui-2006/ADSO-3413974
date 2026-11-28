# Caracterización de la solución

## 1. Identificación del proyecto

| Aspecto | Caracterización |
|---|---|
| Nombre | Sistema de gestión de gimnasio |
| Tipo | Aplicación web para apoyar procesos administrativos y operativos |
| Área | Servicios deportivos y administración de gimnasio |
| Tamaño estimado | Pequeño a mediano en su primera versión; incluye varios módulos relacionados, pero se limita a una sede mientras se confirma el alcance. |
| Equipo de trabajo académico | Un aprendiz prepara individualmente los productos de esta guía. Esto no define el tamaño del equipo que participará en un desarrollo real. |
| Usuarios principales | Administrador, recepcionista y entrenador |
| Estado | Propuesta inicial pendiente de validación con el administrador del gimnasio |

## 2. Necesidad que atiende

El proyecto busca centralizar la información que el gimnasio utiliza para atender a sus socios y organizar sus actividades. Las tareas más importantes son registrar y consultar socios, administrar planes y membresías, registrar pagos, controlar asistencias, programar clases y consultar reportes básicos.

La solución no pretende reemplazar un sistema contable completo ni administrar rutinas deportivas personalizadas. Su alcance inicial está enfocado en el registro y seguimiento de la operación diaria.

## 3. Cuatro características solicitadas para la selección de metodología

### 3.1 Tipo de proyecto

Se propone una aplicación web de gestión. El personal utilizaría la solución desde los equipos disponibles en el gimnasio. La tecnología y el alojamiento se decidirán en la etapa de diseño; en este producto no se fija un framework ni una infraestructura como si ya estuvieran aprobados.

### 3.2 Tamaño del equipo

Para el desarrollo académico de esta entrega se trabaja de manera individual. En el entorno real se espera participación del administrador y consulta a recepción y entrenamiento para conocer las reglas. No se cuenta todavía con una definición del equipo técnico que tendría el proyecto real.

### 3.3 Estabilidad de los requisitos

Se considera media. Las funciones generales de socios, membresías, pagos y asistencias están identificadas, pero las reglas concretas de precios, renovación, descuentos, ingreso con deuda, cupos y reportes todavía necesitan confirmación. Por eso se requiere una forma de trabajo que permita ajustar el análisis sin rehacer todos los documentos.

### 3.4 Disponibilidad del cliente o usuario experto

No está confirmada. Como supuesto para planear, se propone una reunión breve semanal con el administrador y consultas puntuales con recepción y entrenadores. Si esa disponibilidad no existe, se deben acordar sesiones de validación alternativas y no dar por aprobadas las reglas sin evidencia.

## 4. Alcance de la primera versión

**Incluye:** inicio de sesión del personal, socios, planes, membresías, renovaciones, pagos, comprobantes, descuentos autorizados, asistencias, validación de vigencia, horarios, asignaciones de entrenadores, consultas de horarios y reportes básicos.

**Fuera del alcance inicial:** aplicación móvil independiente, portal de socios, pasarela bancaria, biometría, control físico de torniquetes, inventario, nómina, contabilidad integral y múltiples sedes. La lista puede cambiar si el administrador lo solicita y se aprueba el impacto.

## 5. Riesgos de análisis

| Riesgo | Posible efecto | Acción para reducirlo |
|---|---|---|
| No se confirman reglas de membresía | El sistema puede permitir o bloquear ingresos de forma incorrecta. | Validar la regla con el administrador antes de cerrar el modelo. |
| No se conocen los medios de pago | El registro de pagos puede quedar incompleto. | Levantar los medios aceptados y datos que exige el comprobante. |
| No se define quién registra asistencia | Los permisos pueden asignarse mal. | Acordar el proceso con recepción y entrenadores. |
| Se amplía el alcance a varias sedes | Se deben ajustar socios, usuarios, horarios y reportes. | Mantener el supuesto de una sede y registrar el cambio si se confirma otra cosa. |
| Personal no adopta el sistema | Se continúa utilizando registros separados. | Revisar prototipos con usuarios y planear inducción. |

## 6. Conclusión

El proyecto tiene un alcance manejable para una primera versión y sus requisitos principales se pueden organizar por módulos. Como los detalles de negocio aún no están confirmados, se recomienda una metodología iterativa con revisiones frecuentes. La selección se justifica en el documento de comparación y debe revisarse si cambia la disponibilidad del usuario experto.

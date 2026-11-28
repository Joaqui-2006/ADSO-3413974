# Insumo inicial de requisitos — Sistema de gestión de gimnasio

**Código:** SG-GYM · **Versión:** 1.1 · **Ficha:** 3413974 · **Autor en GitHub:** `@Joaqui-2006`  
**Estado:** propuesta académica pendiente de validar con el administrador del gimnasio.

> En la revisión del repositorio no se encontró un SRS del sistema de gimnasio. Por eso este documento se construye como insumo nuevo a partir del proyecto que confirmó el aprendiz. Los procesos, permisos, políticas, precios, duraciones de planes y metas de calidad son supuestos de análisis, no acuerdos confirmados. Deben verificarse con el gimnasio antes de considerar aprobada la versión.

## 1. Situación que se busca mejorar

Un gimnasio necesita organizar los datos de sus socios y las operaciones que se realizan en recepción y administración. Entre ellas están registrar personas, consultar sus datos, asignar un plan, renovar una membresía, registrar pagos, controlar la asistencia y organizar las clases.

Cuando la información se lleva en cuadernos o archivos separados, puede tomar más tiempo encontrar los datos, se pueden duplicar registros y existe el riesgo de no identificar oportunamente una membresía vencida. El sistema propuesto busca centralizar esos registros para que el personal autorizado pueda consultarlos y actualizarlos según su rol.

## 2. Objetivo general

Proponer un sistema web que permita administrar socios, planes, membresías, pagos, asistencias y horarios de clases de un gimnasio, con acceso controlado para el personal.

## 3. Alcance de la primera versión

**Incluye:** inicio de sesión del personal; registro, consulta y actualización de socios; configuración de planes; registro y renovación de membresías; registro de pagos y emisión de comprobantes; descuentos bajo una condición autorizada; registro de asistencia y validación de vigencia; gestión de horarios, asignación de entrenadores, consulta de horarios y reportes básicos.

**No incluye inicialmente:** aplicación móvil independiente, portal de autoservicio para socios, pasarela de pago en línea, torniquetes o biometría, inventario de productos, nómina, contabilidad completa ni gestión de múltiples sedes. Estos puntos se dejan para una versión posterior si el gimnasio los solicita.

## 4. Actores

| Actor | Qué necesita hacer | Permisos propuestos |
|---|---|---|
| Personal autorizado (actor general) | Iniciar sesión para utilizar el sistema. | Acceso autenticado; no representa un rol de negocio adicional. |
| Administrador | Configurar planes, horarios, asignaciones y consultar reportes. | Funciones administrativas. |
| Recepcionista | Atender socios, registrar y consultar datos, membresías, pagos y asistencias. | Operación de recepción. |
| Entrenador | Consultar las clases asignadas y, si se autoriza, registrar asistencias. | Consulta de su programación y funciones autorizadas. |

**Generalización UML:** Administrador, Recepcionista y Entrenador son especializaciones de Personal autorizado porque los tres comparten el objetivo de iniciar sesión, pero tienen permisos distintos. La relación no significa que un rol pueda ejecutar las funciones de los otros.

**Socio:** no se modela como actor en esta primera versión porque el socio no ingresa directamente al sistema. Si se incluye un portal para socios, se deberá agregar ese actor y revisar los requisitos.

## 5. Requisitos funcionales

| ID | Requisito | Actor principal / iniciador | Criterio de aceptación propuesto | Prioridad |
|---|---|---|---|---|
| RF-01 | Iniciar sesión | Personal autorizado | Con credenciales válidas se inicia la sesión; con credenciales incorrectas el acceso se rechaza y se informa el resultado. | Alta |
| RF-02 | Registrar socio | Recepcionista | Se guarda la ficha con los campos obligatorios y se advierte si falta información o existe un posible duplicado. | Alta |
| RF-03 | Consultar socio | Recepcionista | Se localiza un socio con un dato de búsqueda permitido y se muestra la información autorizada. | Alta |
| RF-04 | Actualizar datos del socio | Recepcionista | Se modifican los datos permitidos y el sistema confirma que fueron guardados. | Alta |
| RF-05 | Configurar planes de membresía | Administrador | Se crea o actualiza un plan con nombre, duración, precio y condiciones obligatorias. | Alta |
| RF-06 | Registrar membresía | Recepcionista | Se asocia un socio existente con un plan y se guardan las fechas de inicio y vencimiento. | Alta |
| RF-07 | Renovar membresía | Recepcionista | Se registra una renovación y se calcula el periodo conforme a la duración del plan seleccionado. | Alta |
| RF-08 | Registrar pago | Recepcionista | Se registra un pago ligado a un socio y concepto, con fecha, valor y medio de pago. | Alta |
| RF-09 | Emitir comprobante | Se inicia desde RF-08 / CU-08 | Tras registrar correctamente el pago, se genera un comprobante que identifica la operación. | Alta |
| RF-10 | Aplicar descuento | Recepcionista, sujeto a regla o autorización | Solo se aplica cuando hay promoción vigente o autorización válida y el valor queda reflejado en el pago. | Media |
| RF-11 | Registrar asistencia | Recepcionista o entrenador autorizado | Se registra el ingreso con fecha y hora y se muestra el resultado de la validación de membresía. | Alta |
| RF-12 | Validar vigencia de membresía | Se inicia desde RF-11 / CU-11 | Antes de confirmar la asistencia, el sistema comprueba la vigencia y aplica la regla de negocio aprobada. | Alta |
| RF-13 | Gestionar horarios de clase | Administrador | Se crea o modifica una clase con actividad, día, hora, cupo y estado. | Media |
| RF-14 | Asignar entrenador a clase | Administrador | Se asigna un entrenador y se advierte si hay un cruce de horario no permitido. | Media |
| RF-15 | Consultar horarios de clase | Entrenador | El entrenador consulta la programación que tiene asignada. | Media |
| RF-16 | Generar reportes | Administrador | Se consultan reportes por periodo sobre socios, membresías, pagos y asistencias. | Media |

## 6. Requisitos no funcionales

Las metas numéricas son referencias iniciales de diseño y no compromisos contratados. Deben validarse según los equipos, conexión y número real de usuarios del gimnasio.

| ID | Requisito | Criterio de verificación propuesto |
|---|---|---|
| RNF-01 | Usabilidad | En una prueba con una persona que recibió inducción breve, el registro de un socio debe completarse en máximo 3 minutos, sin contar la explicación inicial. |
| RNF-02 | Rendimiento | Con hasta 30 usuarios concurrentes de prueba, al menos 95 % de consultas habituales debe responder en 3 segundos o menos. |
| RNF-03 | Control de acceso | Toda función requiere sesión autenticada; cada rol solo puede abrir las funciones que le fueron asignadas. |
| RNF-04 | Protección de datos | Los datos personales solo se muestran a personal autorizado y las contraseñas no se almacenan en texto legible. |
| RNF-05 | Respaldo y recuperación | Se define una copia diaria y una prueba periódica de restauración, con responsable y registro. |
| RNF-06 | Compatibilidad | La interfaz funciona en versiones vigentes de Chrome y Edge y se adapta a computador y tableta. |
| RNF-07 | Mantenibilidad | Los módulos de socios, membresías, pagos, asistencias y clases quedan separados para reducir el impacto de cambios. |

## 7. Reglas de negocio propuestas

| ID | Regla | Efecto | Estado |
|---|---|---|---|
| RN-01 | El socio debe existir antes de asociarle una membresía. | No se registra una membresía para una persona inexistente. | Por validar |
| RN-02 | La vigencia de la membresía se revisa al registrar asistencia. | Si no cumple la regla aprobada, no se confirma como asistencia válida. | Por validar |
| RN-03 | Todo pago pertenece a un socio y a un concepto. | No se guarda un pago sin esos datos. | Por validar |
| RN-04 | El comprobante se genera después de que el pago se registra correctamente. | Evita soportes de pagos no guardados. | Por validar |
| RN-05 | Un entrenador no puede quedar asignado a dos clases simultáneas, si el gimnasio mantiene esa restricción. | Se detecta el cruce antes de guardar la asignación. | Por validar |
| RN-06 | Los descuentos requieren promoción vigente o autorización. | No se permite aplicar descuentos libres. | Por validar |
| RN-07 | Todo plan debe tener precio y duración definidos. | No se asigna un plan incompleto. | Por validar |

## 8. Preguntas que deben resolverse con el gimnasio

1. ¿Cuántas sedes se administrarán en esta primera versión?
2. ¿Qué datos son obligatorios para registrar a un socio?
3. ¿Cuáles son los planes, precios, duraciones y condiciones reales?
4. ¿Qué ocurre si una membresía vence o hay un saldo pendiente?
5. ¿Qué medios de pago se reciben y qué datos debe mostrar el comprobante?
6. ¿Quién registra las asistencias: recepción, entrenadores o ambos?
7. ¿Las clases tienen cupos? ¿Se necesita inscripción previa?
8. ¿Cómo se resuelven cruces de horarios de entrenadores?
9. ¿Qué reportes necesita el administrador?
10. ¿Los socios tendrán acceso propio en una etapa posterior?

## 9. Validación y control de cambios

| Campo | Registro |
|---|---|
| Persona que valida | Administrador o representante del gimnasio (pendiente) |
| Fecha | Pendiente |
| Decisión | Pendiente |
| Observaciones | Pendiente |
| Versión aprobada | Pendiente |

Cuando se modifique un requisito, se debe revisar también el caso de uso, el diagrama y la matriz de trazabilidad. No se deben dejar identificadores diferentes entre los documentos.

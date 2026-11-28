# Insumo inicial de requisitos — Sistema de gestión de gimnasio

**Versión:** 0.1 · **Estado:** borrador para validar con el encargado del gimnasio  
**Caso de estudio:** Sistema de gestión de gimnasio  
**Autor en GitHub:** @Joaqui-2006 · **Ficha:** 3413974

> Este documento se preparó porque en el repositorio revisado no se encontraron requisitos previos del sistema de gimnasio. Por eso, los requisitos de esta versión son una **propuesta inicial**, construida a partir del tema confirmado por el aprendiz. Antes de presentar la entrega como definitiva, se deben validar con el propietario o administrador del gimnasio. No se debe afirmar que estas reglas ya fueron aprobadas por un cliente.

## 1. Situación que se busca mejorar

En un gimnasio se necesita llevar control de los socios, los planes que tienen contratados, los pagos, las asistencias y las clases que se ofrecen. Cuando esa información se maneja en cuadernos o archivos separados, puede ser difícil saber rápidamente si una membresía está vigente, cuándo debe renovarse un socio o cuántas personas asistieron en un periodo.

El sistema propuesto busca reunir esa información en un solo lugar para que el personal autorizado pueda consultar y actualizar los datos sin depender de varios registros separados.

## 2. Objetivo general

Desarrollar un sistema que permita administrar la información básica de los socios, sus membresías y pagos, y llevar el control de asistencias y horarios de clases del gimnasio.

## 3. Alcance inicial propuesto

**Incluye:**

- Acceso al sistema mediante usuario y contraseña para el personal.
- Registro, consulta y actualización de socios.
- Creación y actualización de planes de membresía.
- Registro y renovación de membresías.
- Registro de pagos y emisión de comprobantes.
- Registro de asistencia, previa validación de la vigencia de la membresía.
- Gestión de horarios de clases y asignación de entrenadores.
- Consulta de reportes básicos de socios, membresías, pagos y asistencia.

**No incluye en esta primera versión:**

- Aplicación móvil independiente.
- Portal de autoservicio para que cada socio gestione su cuenta.
- Integración con bancos o pasarelas de pago en línea.
- Control de inventario de suplementos o productos.
- Nómina, liquidación de salarios o gestión contable completa.
- Control de acceso mediante torniquetes, huella o reconocimiento facial.

Estos puntos se dejan por fuera para mantener un alcance inicial manejable. Se pueden revisar después si el gimnasio los necesita.

## 4. Actores propuestos

| Actor | Participación en el sistema |
|---|---|
| Administrador | Configura planes, horarios, asignaciones y consulta reportes. También puede gestionar usuarios y socios según los permisos que se definan. |
| Recepcionista | Registra y consulta socios, registra membresías, renovaciones, pagos y asistencias. |
| Entrenador | Consulta los horarios de clases y registra o apoya el control de asistencia, según la política del gimnasio. |

**Supuesto:** en esta versión inicial, los socios no ingresan directamente al sistema. La atención se realiza por medio del personal del gimnasio. Si el gimnasio desea un portal para socios, este alcance debe cambiarse y se debe agregar el actor correspondiente.

## 5. Requisitos funcionales propuestos

Los requisitos se escriben como acciones que el sistema debe permitir. Los criterios de aceptación ayudan a comprobar cada uno durante las pruebas.

| ID | Requisito funcional | Actor principal | Criterio de aceptación propuesto | Prioridad |
|---|---|---|---|---|
| RF-01 | Iniciar sesión | Personal del gimnasio | El sistema permite ingresar con credenciales válidas y rechaza credenciales incorrectas sin abrir la sesión. | Alta |
| RF-02 | Registrar socio | Recepcionista | Se puede guardar un socio con los datos obligatorios definidos por el gimnasio y el sistema informa si falta algún dato requerido. | Alta |
| RF-03 | Actualizar datos del socio | Recepcionista | El personal autorizado puede modificar los datos permitidos y consultar la confirmación del cambio. | Alta |
| RF-04 | Consultar socio | Recepcionista | Se puede localizar un socio mediante un dato de búsqueda definido, como nombre o número de identificación, y ver su ficha. | Alta |
| RF-05 | Configurar planes de membresía | Administrador | El administrador puede crear o actualizar planes con nombre, duración, precio y condiciones. | Alta |
| RF-06 | Registrar membresía | Recepcionista | El sistema permite asociar un socio con un plan y registrar fecha de inicio y fecha de vencimiento. | Alta |
| RF-07 | Renovar membresía | Recepcionista | El sistema permite registrar la renovación de un socio y calcular el nuevo periodo según el plan seleccionado. | Alta |
| RF-08 | Registrar pago | Recepcionista | Se registra el pago asociado al socio y al concepto correspondiente, con fecha, valor y medio de pago. | Alta |
| RF-09 | Emitir comprobante | Sistema | Después de registrar correctamente un pago, el sistema genera un comprobante que permite identificar la operación. | Alta |
| RF-10 | Registrar asistencia | Recepcionista / Entrenador | El personal registra la asistencia del socio y el sistema guarda la fecha y hora del registro. | Alta |
| RF-11 | Gestionar horarios de clase | Administrador | El administrador puede crear o modificar clases indicando actividad, horario, cupo y estado. | Media |
| RF-12 | Asignar entrenador a clase | Administrador | El sistema permite asignar un entrenador a una clase y evita guardar la asignación si falta información obligatoria. | Media |
| RF-13 | Generar reportes | Administrador | El administrador puede consultar reportes básicos por rango de fechas sobre socios, membresías, pagos y asistencias. | Media |

## 6. Requisitos no funcionales propuestos

Los valores que aparecen a continuación son metas iniciales de trabajo, no compromisos confirmados del gimnasio. Deben revisarse con el usuario antes de cerrar el SRS.

| ID | Requisito no funcional | Criterio de verificación propuesto |
|---|---|---|
| RNF-01 | Usabilidad | Un usuario del personal que haya recibido una explicación básica debe poder completar el registro de un socio en un máximo de 3 minutos durante una prueba de uso. |
| RNF-02 | Rendimiento | En condiciones normales de uso y con hasta 30 usuarios concurrentes de prueba, las consultas habituales deberían responder en 3 segundos o menos en al menos el 95 % de las pruebas. |
| RNF-03 | Seguridad de acceso | Las funciones de administración deben estar disponibles solo para usuarios autenticados y autorizados según su rol. |
| RNF-04 | Protección de información | El sistema debe limitar la consulta de datos personales al personal autorizado y evitar mostrar contraseñas en texto legible. |
| RNF-05 | Disponibilidad y respaldo | Se debe definir un procedimiento de copia de seguridad y recuperación; como meta inicial, realizar una copia diaria y comprobar periódicamente que pueda restaurarse. |
| RNF-06 | Compatibilidad y adaptación | La interfaz debe poder utilizarse en las versiones vigentes de Chrome y Edge y adaptarse a pantallas de computador y tableta. |

## 7. Reglas de negocio iniciales

| ID | Regla propuesta | Pendiente de confirmar |
|---|---|---|
| RN-01 | Un socio debe estar registrado antes de asociarle una membresía. | Sí |
| RN-02 | Una asistencia solo se registra si la membresía del socio está vigente en la fecha y hora de ingreso. | Sí |
| RN-03 | Todo pago registrado debe quedar asociado a un socio y a un concepto. | Sí |
| RN-04 | Un comprobante se genera únicamente cuando el pago queda registrado correctamente. | Sí |
| RN-05 | Un entrenador solo puede ser asignado a una clase en los horarios permitidos por el gimnasio. | Sí |
| RN-06 | Los descuentos se aplican únicamente cuando exista una promoción vigente o autorización del administrador. | Sí |

## 8. Supuestos y preguntas para validar

1. ¿El gimnasio tiene una sola sede o necesita manejar varias?
2. ¿Qué datos son obligatorios al registrar un socio?
3. ¿Cuáles son los planes reales, su duración, precio y condiciones?
4. ¿Se permite el ingreso cuando la membresía está vencida pero hay un pago pendiente?
5. ¿Quién puede registrar pagos y qué medios de pago se aceptan?
6. ¿El gimnasio ofrece clases grupales con cupos o solo maneja horarios de entrenadores?
7. ¿El entrenador puede registrar asistencias o solo el personal de recepción?
8. ¿Los socios necesitan consultar su información desde internet?
9. ¿Qué reportes utiliza actualmente el administrador?
10. ¿Quién será la persona encargada de revisar y aprobar los requisitos?

## 9. Estado del documento

Este insumo permite construir el primer modelo de casos de uso, pero **no reemplaza la validación del cliente ni un SRS aprobado**. Las respuestas a las preguntas pendientes deben registrarse en una nueva versión del documento y reflejarse en la matriz de trazabilidad y en el diagrama.

# Matriz de trazabilidad: requisito funcional → caso de uso

## 1. Propósito

Esta matriz permite revisar que las funciones solicitadas para el sistema de gestión de gimnasio tengan un caso de uso que las represente. Se toma como base el insumo inicial de requisitos incluido en esta carpeta.

## 2. Casos de uso

| ID | Caso de uso | Actor principal | Descripción breve |
|---|---|---|---|
| CU-01 | Iniciar sesión | Usuario interno | Permite al personal autenticarse para acceder a las funciones autorizadas. |
| CU-02 | Registrar socio | Recepcionista | Crea la ficha de una persona que se inscribe en el gimnasio. |
| CU-03 | Actualizar datos del socio | Recepcionista | Modifica información permitida de un socio ya registrado. |
| CU-04 | Consultar socio | Recepcionista | Busca y consulta la ficha de un socio. |
| CU-05 | Configurar planes de membresía | Administrador | Crea o actualiza planes, precios, duración y condiciones. |
| CU-06 | Registrar membresía | Recepcionista | Asocia un plan a un socio y define el periodo contratado. |
| CU-07 | Renovar membresía | Recepcionista | Registra un nuevo periodo de membresía para un socio. |
| CU-08 | Registrar pago | Recepcionista | Registra el pago relacionado con una membresía u otro concepto permitido. |
| CU-09 | Emitir comprobante | Sistema | Genera el comprobante de un pago registrado correctamente. |
| CU-10 | Registrar asistencia | Recepcionista / Entrenador | Registra la entrada o asistencia del socio. |
| CU-11 | Validar membresía vigente | Sistema | Comprueba que la membresía esté vigente antes de aceptar la asistencia. |
| CU-12 | Gestionar horarios de clase | Administrador | Crea o modifica los horarios de las clases del gimnasio. |
| CU-13 | Asignar entrenador a clase | Administrador | Relaciona un entrenador con una clase programada. |
| CU-14 | Consultar horarios de clase | Entrenador | Permite al entrenador revisar las clases que tiene programadas. |
| CU-15 | Generar reportes | Administrador | Consulta información resumida de socios, membresías, pagos y asistencias. |
| CU-16 | Aplicar descuento | Administrador / Recepcionista autorizado | Aplica una promoción o descuento cuando se cumplen las condiciones definidas. |

## 3. Matriz de cobertura

| Requisito | Resumen | Caso(s) de uso relacionado(s) | Cobertura | Observación |
|---|---|---|---|---|
| RF-01 | Iniciar sesión | CU-01 | Sí | La autenticación aplica al personal interno. |
| RF-02 | Registrar socio | CU-02 | Sí | Se registra una ficha nueva. |
| RF-03 | Actualizar datos del socio | CU-03 | Sí | Se actualizan datos permitidos. |
| RF-04 | Consultar socio | CU-04 | Sí | Se localiza la ficha del socio. |
| RF-05 | Configurar planes de membresía | CU-05 | Sí | El administrador gestiona las condiciones de los planes. |
| RF-06 | Registrar membresía | CU-06 | Sí | La membresía se asocia al socio y al plan seleccionado. La relación con un pago se confirmará con el gimnasio. |
| RF-07 | Renovar membresía | CU-07 | Sí | La renovación registra el nuevo periodo. La política de pago se confirmará con el gimnasio. |
| RF-08 | Registrar pago | CU-08, CU-16 | Sí | CU-16 amplía el flujo solo si aplica un descuento. |
| RF-09 | Emitir comprobante | CU-09 | Sí | Se incluye después de un pago exitoso. |
| RF-10 | Registrar asistencia | CU-10, CU-11 | Sí | Antes de guardar la asistencia se valida la vigencia. |
| RF-11 | Gestionar horarios de clase | CU-12, CU-14 | Sí | El administrador configura y el entrenador consulta. |
| RF-12 | Asignar entrenador a clase | CU-13 | Sí | Se registra la asignación. |
| RF-13 | Generar reportes | CU-15 | Sí | Se consultan reportes por rango de fechas. |

## 4. Resultado de cobertura

- Requisitos funcionales incluidos: **13**.
- Requisitos funcionales relacionados con al menos un caso de uso: **13**.
- Requisitos funcionales sin cobertura: **0**.
- Cobertura: **100 % (13 de 13)**.

El resultado supera el mínimo del 90 % que solicita la rúbrica del Producto 1. Este porcentaje corresponde a la matriz de esta versión; si el cliente agrega o elimina requisitos, se debe volver a calcular.

## 5. Requisitos no funcionales

Los requisitos no funcionales no se relacionan con un caso de uso específico como si fueran una función. Se verifican sobre el sistema completo o sobre varios casos de uso. Por eso se mantienen identificados en el documento de requisitos y no se cuentan dentro del porcentaje de cobertura funcional.

| ID | Requisito no funcional | Elementos afectados |
|---|---|---|
| RNF-01 | Usabilidad | CU-02, CU-03, CU-04, CU-06, CU-07, CU-08, CU-10 |
| RNF-02 | Rendimiento | CU-04, CU-15 y consultas habituales |
| RNF-03 | Seguridad de acceso por rol | CU-01 y todas las funciones restringidas |
| RNF-04 | Protección de información personal | CU-02, CU-03, CU-04, CU-08, CU-15 |
| RNF-05 | Disponibilidad y respaldo | Información gestionada por todos los módulos |
| RNF-06 | Compatibilidad y adaptación | Todas las pantallas del sistema |

## 6. Relaciones UML que se usan en el diagrama

- **CU-08 Registrar pago `<<include>>` CU-09 Emitir comprobante:** se representa como comportamiento incluido porque el comprobante se genera siempre que el registro del pago finaliza correctamente. No es una opción que el usuario decida omitir en el flujo normal.
- **CU-10 Registrar asistencia `<<include>>` CU-11 Validar membresía vigente:** se incluye porque la validación es un paso obligatorio antes de guardar la asistencia, según la regla de negocio propuesta.
- **CU-16 Aplicar descuento `<<extend>>` CU-08 Registrar pago:** se representa como extensión porque el pago se puede registrar sin descuento. La extensión ocurre solo cuando hay una promoción vigente o una autorización válida.
- **Generalización de actores:** Administrador, Recepcionista y Entrenador especializan al actor general Usuario interno. Los tres comparten la necesidad de iniciar sesión, pero cada uno tiene permisos distintos.

## 7. Pendientes de validación

La cobertura es completa con los requisitos propuestos. Falta confirmar con el administrador las reglas de pago, descuentos, acceso, horarios y reportes. Si el cliente no aprueba una función, no se debe dejar como requisito confirmado solo para conservar el porcentaje.

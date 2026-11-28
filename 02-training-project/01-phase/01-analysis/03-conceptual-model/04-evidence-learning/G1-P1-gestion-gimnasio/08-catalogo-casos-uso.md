# Catálogo de casos de uso — Sistema de gestión de gimnasio

**Versión:** 1.1 · **Estado:** propuesta para validar. Los permisos y reglas de negocio deben confirmarse con el administrador.

## 1. Acceso común

| ID | Caso de uso | Actor iniciador | Objetivo | Precondición | Resultado |
|---|---|---|---|---|---|
| CU-01 | Iniciar sesión | Personal autorizado | Acceder al sistema con una cuenta válida. | El usuario tiene una cuenta activa. | Se inicia una sesión y se cargan las funciones permitidas para su rol. |

**Flujo principal:** 1) El usuario abre el acceso. 2) Ingresa usuario y contraseña. 3) El sistema valida las credenciales. 4) El sistema identifica el rol. 5) Se habilitan las opciones permitidas. 6) Se muestra la pantalla inicial.  
**Alterno:** el usuario solicita recuperar acceso, si esa función se habilita.  
**Excepción:** las credenciales no son válidas o la cuenta está inactiva; el acceso se rechaza.

## 2. Socios y membresías

| ID | Caso de uso | Actor principal | Objetivo | Precondición | Resultado esperado |
|---|---|---|---|---|---|
| CU-02 | Registrar socio | Recepcionista | Crear la ficha de una persona que se inscribe. | El recepcionista inició sesión. | El socio queda registrado con identificador y datos obligatorios. |
| CU-03 | Consultar socio | Recepcionista | Encontrar la ficha de un socio. | El usuario tiene permiso de consulta. | Se muestra la información autorizada. |
| CU-04 | Actualizar datos del socio | Recepcionista | Mantener los datos permitidos al día. | El socio existe. | Los cambios quedan guardados. |
| CU-05 | Configurar planes de membresía | Administrador | Crear o modificar los planes disponibles. | El administrador inició sesión con permiso administrativo. | El plan queda disponible con duración, precio y condiciones. |
| CU-06 | Registrar membresía | Recepcionista | Asociar un socio con un plan. | El socio y el plan existen y están habilitados. | Se guarda la membresía con fechas. |
| CU-07 | Renovar membresía | Recepcionista | Registrar un nuevo periodo para un socio. | El socio tiene historial de membresía y se ha seleccionado el plan aplicable. | Se registra la renovación y el nuevo periodo de vigencia. |

### CU-02 — Registrar socio (flujo detallado)

**Flujo principal:** 1) El recepcionista busca si la persona ya existe. 2) Selecciona registrar socio. 3) Ingresa los datos requeridos. 4) El sistema valida campos y posible duplicado. 5) El recepcionista confirma. 6) El sistema guarda la ficha y muestra el identificador.  
**Alterno:** la persona ya está registrada; el recepcionista abre la ficha existente y no crea otra.  
**Excepción:** falta un dato obligatorio; el sistema indica qué debe completarse.

## 3. Pagos y asistencia

| ID | Caso de uso | Actor iniciador | Objetivo | Precondición | Resultado esperado |
|---|---|---|---|---|---|
| CU-08 | Registrar pago | Recepcionista | Dejar constancia de un pago asociado a un socio y concepto. | El socio existe y se conoce el concepto y valor. | El pago queda registrado con fecha, valor y medio de pago. |
| CU-09 | Emitir comprobante | CU-08 lo incluye | Generar soporte del pago guardado. | El registro del pago terminó correctamente. | Se genera un comprobante que identifica la operación. |
| CU-10 | Aplicar descuento | Recepcionista, por condición de extensión | Aplicar una promoción o descuento autorizado al pago. | Se está registrando un pago y se cumple la condición de descuento. | El valor descontado queda reflejado en el total y en el registro. |
| CU-11 | Registrar asistencia | Recepcionista o entrenador autorizado | Registrar que un socio ingresó al gimnasio. | El socio puede ser identificado y el usuario tiene permiso. | Se guarda fecha y hora y se muestra el resultado de la validación. |
| CU-12 | Validar vigencia de membresía | CU-11 lo incluye | Comprobar si la membresía permite marcar la asistencia como válida. | Se está intentando registrar la asistencia. | El sistema informa si cumple la regla de vigencia aprobada. |

### CU-08 — Registrar pago (flujo detallado)

**Flujo principal:** 1) El recepcionista consulta al socio. 2) Selecciona el concepto pendiente. 3) Verifica el valor a pagar. 4) Si existe una promoción válida o autorización, se ejecuta CU-10. 5) Selecciona el medio de pago. 6) Confirma la operación. 7) El sistema registra el pago y ejecuta CU-09 para emitir el comprobante.  
**Alterno:** no se aplica descuento; se registra el valor completo.  
**Excepción:** faltan datos o el registro del pago no puede completarse; no se genera comprobante.

### CU-11 — Registrar asistencia (flujo detallado)

**Flujo principal:** 1) El usuario autorizado identifica al socio. 2) Inicia el registro de asistencia. 3) El sistema ejecuta CU-12 para consultar la vigencia. 4) El sistema presenta el resultado. 5) Si la regla se cumple, el usuario confirma. 6) El sistema guarda fecha y hora.  
**Alterno:** el socio tiene varias membresías históricas y el sistema identifica la que aplica según la regla aprobada.  
**Excepción:** no hay membresía vigente; el sistema informa el resultado y no guarda la asistencia como válida.

## 4. Administración, clases y reportes

| ID | Caso de uso | Actor principal | Objetivo | Precondición | Resultado esperado |
|---|---|---|---|---|---|
| CU-13 | Gestionar horarios de clase | Administrador | Crear, consultar o modificar la programación. | El administrador tiene permiso de programación. | El horario queda guardado con actividad, día, hora, cupo y estado. |
| CU-14 | Asignar entrenador a clase | Administrador | Asociar un entrenador con una clase. | La clase y el entrenador existen. | La asignación queda registrada si cumple las reglas. |
| CU-15 | Consultar horarios de clase | Entrenador | Revisar las clases que tiene programadas. | El entrenador tiene una sesión válida y asignaciones. | Se muestran sus horarios. |
| CU-16 | Generar reportes | Administrador | Consultar información resumida de operación. | El administrador tiene permisos y existe información para el periodo. | Se presenta el reporte según el filtro seleccionado. |

## 5. Relaciones UML

| Caso base | Relación | Caso relacionado | Justificación |
|---|---|---|---|
| CU-08 Registrar pago | `«include»` | CU-09 Emitir comprobante | El comprobante se genera tras un registro de pago exitoso. |
| CU-11 Registrar asistencia | `«include»` | CU-12 Validar vigencia de membresía | La vigencia se valida antes de confirmar la asistencia. |
| CU-10 Aplicar descuento | `«extend»` | CU-08 Registrar pago | Solo se ejecuta cuando existe promoción vigente o autorización. Punto de extensión: antes de confirmar el valor final. |

La generalización de actores se explica y se representa en `05A-acceso-y-generalizacion.png`: los roles especializados comparten el objetivo de iniciar sesión, pero mantienen funciones diferentes.

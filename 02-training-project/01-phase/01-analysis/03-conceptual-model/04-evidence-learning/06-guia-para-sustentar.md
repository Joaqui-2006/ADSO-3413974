# Guía breve para explicar el Producto 1

Este archivo sirve para practicar la explicación oral. No reemplaza los artefactos ni debe memorizarse palabra por palabra.

## ¿Qué problema busca resolver el sistema?

El sistema reúne el registro de socios, membresías, pagos y asistencias, además de los horarios de clase. Así el personal puede consultar la información desde un mismo lugar y revisar, por ejemplo, si una membresía está vigente antes de registrar una asistencia.

## ¿Por qué se propuso una aplicación web?

Porque el personal del gimnasio necesita consultar y actualizar información desde los equipos que utiliza en la administración. La elección final de alojamiento, tecnologías y dispositivos corresponde a la etapa de diseño y debe confirmarse con el cliente.

## ¿Por qué se eligió Scrum adaptado?

Porque permite ordenar el trabajo por prioridades y revisar funciones en periodos cortos. Como el trabajo académico lo desarrolla un aprendiz, se aplican prácticas de Scrum de forma individual; no se afirma que exista un equipo Scrum completo. La selección depende de que el administrador pueda revisar avances con cierta regularidad.

## ¿Qué significa `<<include>>` en el diagrama?

Es un comportamiento que el caso principal necesita ejecutar siempre. Por ejemplo, registrar una asistencia incluye validar que la membresía esté vigente. Si la validación falla, el sistema no debe guardar la asistencia como válida.

También, registrar un pago incluye emitir un comprobante cuando el pago queda registrado correctamente.

## ¿Qué significa `<<extend>>`?

Es un comportamiento opcional o condicionado que amplía un caso base. Aplicar un descuento extiende el registro de pago porque no todos los pagos tienen descuento; solo se usa cuando existe una promoción válida o una autorización. La flecha de `extend` sale del caso que amplía (Aplicar descuento) y apunta al caso base (Registrar pago).

## ¿Qué significa la generalización de actores?

Administrador, Recepcionista y Entrenador son tipos de Usuario interno. Comparten el acceso mediante inicio de sesión, pero cada rol tiene permisos y funciones diferentes. Por eso se representa un actor general y tres actores especializados.

## ¿Cómo se calculó la cobertura?

Se tomaron los 13 requisitos funcionales de la versión 0.1 y se verificó que cada uno estuviera relacionado con uno o más casos de uso. Los 13 tienen relación, por eso la cobertura inicial es 13 / 13 = 100 %. Los requisitos no funcionales se verifican sobre el sistema y no se cuentan como funciones en ese porcentaje.

## Preguntas que debes poder responder

1. ¿Quién confirmó que el gimnasio necesita estas funciones?
   - Respuesta honesta: todavía no se ha confirmado con el administrador; son propuestas iniciales para validar.
2. ¿Por qué el socio no aparece como actor?
   - Porque el alcance propuesto es de uso interno. No se incluye un portal de autoservicio para socios en esta primera versión. Si el cliente lo solicita, se agrega ese actor y sus casos de uso.
3. ¿Qué cambiarías si el gimnasio tiene dos sedes?
   - Se debe revisar el alcance, agregar la sede como concepto del negocio, definir qué usuarios pueden trabajar en cada sede y actualizar requisitos, casos de uso y trazabilidad.
4. ¿Qué pasa si el gimnasio permite entrar con una membresía vencida pero con pago pendiente?
   - Se debe revisar la regla de negocio RN-02 y modificar el flujo de validación de asistencia. No se debe cambiar sin aprobación del administrador.
5. ¿Qué artefactos se actualizan si aparece un nuevo requisito?
   - El documento de requisitos, el diagrama de casos de uso, la matriz de trazabilidad y el plan si el cambio modifica el trabajo.

## Advertencia

Los requisitos, roles, políticas y metas numéricas de esta carpeta son una base propuesta. Debes confirmar los detalles reales del gimnasio y corregir el contenido antes de presentarlo como definitivo.

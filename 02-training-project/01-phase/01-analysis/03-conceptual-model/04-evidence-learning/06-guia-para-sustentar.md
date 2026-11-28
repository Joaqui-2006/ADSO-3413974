# Guía para sustentar G1 — Producto 1

Este material sirve para practicar la explicación. No hay que memorizarlo palabra por palabra; la idea es comprender por qué se tomó cada decisión y decir qué parte sigue pendiente de validar.

## 1. ¿Qué problema busca resolver el sistema?

El sistema reúne la información de socios, membresías, pagos, asistencias y horarios de clases. Así el personal puede consultar los datos desde un solo lugar y revisar, por ejemplo, si la membresía está vigente antes de confirmar una asistencia.

## 2. ¿Por qué se propuso una aplicación web?

Porque el personal del gimnasio necesita consultar y actualizar la información desde los equipos que utilice para la administración. La tecnología final, el alojamiento y los dispositivos se deciden en la fase de diseño; no están confirmados en este análisis.

## 3. ¿Por qué se seleccionó Scrum adaptado?

La comparación ponderada dio 4,40 sobre 5 a Scrum, el resultado más alto de las cuatro alternativas evaluadas. Permite trabajar por partes y revisar cada avance con el administrador. Como el trabajo académico se realiza individualmente, se utilizan prácticas de planificación y revisión sin afirmar que existe un equipo Scrum formal.

## 4. ¿Qué es la frontera del sistema?

Es el rectángulo que representa qué funciones pertenecen al software. Los actores se ubican por fuera porque son personas o roles que interactúan con el sistema.

## 5. ¿Por qué se usa generalización de actores?

Administrador, Recepcionista y Entrenador son tipos de Personal autorizado. Los tres necesitan iniciar sesión, pero no tienen los mismos permisos. Por eso las funciones administrativas se conectan con Administrador, las de recepción con Recepcionista y la consulta de programación con Entrenador.

## 6. ¿Qué significa `«include»`?

Significa que el caso base necesita ejecutar el comportamiento incluido como parte de su flujo.

- CU-08 Registrar pago incluye CU-09 Emitir comprobante porque, una vez registrado el pago correctamente, se genera el soporte.
- CU-11 Registrar asistencia incluye CU-12 Validar vigencia porque el sistema debe revisar la membresía antes de confirmar la asistencia.

La flecha discontinua apunta del caso principal hacia el incluido.

## 7. ¿Qué significa `«extend»`?

Representa un comportamiento opcional o condicionado. CU-10 Aplicar descuento extiende CU-08 Registrar pago porque no todos los pagos llevan descuento; solo se aplica si hay promoción vigente o autorización válida. La flecha apunta desde el caso que extiende hacia el caso base.

## 8. ¿Qué significa el 100 % de cobertura?

Significa que los 16 requisitos funcionales propuestos tienen relación con uno o más casos de uso. No significa que el sistema esté construido ni que el administrador haya aprobado los requisitos.

## 9. Preguntas que debes poder responder

**¿Quién confirmó que el gimnasio necesita estas funciones?**  
Todavía no hay una validación registrada del administrador. Por eso los requisitos están marcados como propuesta inicial.

**¿Por qué el socio no aparece como actor?**  
Porque la primera versión es de uso interno. No se ha incluido un portal para que los socios entren directamente al sistema. Si el gimnasio lo solicita, se debe agregar ese actor y revisar el alcance.

**¿Por qué validar la membresía al registrar asistencia?**  
Porque es una regla de negocio propuesta: antes de marcar la asistencia como válida se debe revisar si la membresía está vigente. El administrador debe confirmar qué pasa si existe deuda o una excepción.

**¿Por qué el descuento es `extend` y no `include`?**  
Porque no todos los pagos tienen descuento. Solo ocurre si se cumple una condición. Si fuera obligatorio en todo pago, no sería una extensión.

**¿Qué documentos actualizas si cambia un requisito?**  
El insumo de requisitos, el catálogo de casos de uso, el diagrama y la matriz de trazabilidad. Si cambia el alcance o el tiempo, también el plan de análisis.

**¿Qué se debe verificar antes de entregar?**  
Que el administrador revise las reglas, que el archivo Draw.io abra, que los diagramas coincidan con los IDs de la matriz y que el README tenga la declaración de IA y los enlaces reales a los commits.

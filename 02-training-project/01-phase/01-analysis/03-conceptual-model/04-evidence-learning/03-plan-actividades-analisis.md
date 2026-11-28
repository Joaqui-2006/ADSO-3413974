# Plan de actividades de análisis

## 1. Objetivo

Organizar las actividades necesarias para conocer cómo trabaja el gimnasio, definir los requisitos del sistema y dejar listos los modelos que permitan revisar el alcance antes de iniciar el diseño y la construcción.

El plan sigue una forma de trabajo iterativa, con priorización y revisiones cortas. Las fechas que aparecen son **fechas tentativas de recuperación y organización del trabajo**, porque el plazo original de G1 indicado por la ficha fue el 28 de noviembre de 2026 a las 6:00 a. m. y ya pasó. El aprendiz debe consultar al instructor si acepta una entrega posterior y reprogramar estas fechas según la respuesta.

## 2. Roles

| Rol | Responsabilidad |
|---|---|
| Aprendiz / analista | Preparar entrevistas, documentar requisitos, elaborar los modelos, mantener la matriz y corregir los documentos. |
| Administrador del gimnasio (por confirmar) | Explicar reglas del negocio, priorizar necesidades y revisar los resultados del análisis. |
| Recepcionista (por confirmar) | Describir el registro de socios, membresías, pagos y asistencias. |
| Entrenador (por confirmar) | Explicar la programación de clases y el control de asistencia relacionado con las actividades. |

## 3. Actividades programadas

| ID | Actividad | Descripción | Responsable | Fecha tentativa | Entregable / evidencia |
|---|---|---|---|---|---|
| A1 | Reconocer el proceso actual | Identificar cómo se registran socios, planes, pagos y asistencias; anotar problemas y responsables. | Aprendiz, con información del administrador y recepción | 29/11/2026 | Resumen del proceso actual y lista de preguntas respondidas. |
| A2 | Identificar actores y necesidades | Confirmar quién usa el sistema y qué necesita hacer cada rol. | Aprendiz | 29/11/2026 | Tabla de actores, necesidades y permisos por validar. |
| A3 | Elaborar y clasificar requisitos | Redactar requisitos funcionales y no funcionales, cada uno con identificador y criterio de aceptación. | Aprendiz | 30/11/2026 | Insumo de requisitos versión 0.2. |
| A4 | Priorizar y revisar requisitos | Revisar la importancia de cada función y resolver dudas con el administrador o su delegado. | Aprendiz y administrador (por confirmar) | 01/12/2026 | Lista priorizada y registro de observaciones. |
| A5 | Elaborar el diagrama de casos de uso | Representar actores, frontera del sistema, casos de uso y relaciones UML. | Aprendiz | 02/12/2026 | Archivo editable `.drawio` e imagen `.svg`/`.png`. |
| A6 | Construir la matriz de trazabilidad | Relacionar cada requisito funcional con el caso de uso que lo atiende y revisar los que falten. | Aprendiz | 03/12/2026 | Matriz requisito → caso de uso con porcentaje de cobertura. |
| A7 | Validar y ajustar los modelos | Revisar nombres, actores, relaciones, requisitos no cubiertos y consistencia entre documentos. | Aprendiz; revisión del administrador si está disponible | 04/12/2026 | Lista de ajustes y versión corregida de los artefactos. |
| A8 | Cerrar el paquete de análisis | Revisar la carpeta, completar el README, comprobar los enlaces y preparar la sustentación. | Aprendiz | 04/12/2026 | Carpeta G1-P1 lista para revisión, con fuentes e imágenes. |

## 4. Priorización

| Prioridad | Actividades | Razón |
|---|---|---|
| Alta | A1, A2, A3, A4 | Sin conocer los procesos y validar requisitos no se puede asegurar que el modelo represente el trabajo del gimnasio. |
| Alta | A5, A6 | El diagrama y la matriz son artefactos obligatorios para el producto y permiten comprobar cobertura. |
| Media | A7, A8 | La revisión final permite encontrar inconsistencias y dejar la entrega documentada. |

## 5. Seguimiento

Al finalizar cada actividad se debe revisar si el entregable quedó completo y si depende de una respuesta del administrador. Las preguntas pendientes se anotan, no se resuelven inventando reglas.

Cuando un requisito cambie, se debe actualizar como mínimo el documento de requisitos, el diagrama de casos de uso y la matriz de trazabilidad. Si el cambio afecta fechas o alcance, también se actualiza este plan.

## 6. Criterio de cierre

El análisis se considera listo para pasar a diseño cuando:

- Los actores y el alcance estén validados.
- Los requisitos funcionales y no funcionales tengan identificador y criterio de aceptación.
- El diagrama cumpla los mínimos definidos en la rúbrica.
- La matriz cubra al menos el 90 % de los requisitos funcionales.
- Las decisiones pendientes estén registradas y tengan responsable de resolverlas.

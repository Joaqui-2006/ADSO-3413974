# Comparación y selección de metodología de desarrollo

## 1. Propósito

Se comparan cuatro metodologías vistas en el área de desarrollo de software para seleccionar la que mejor se ajuste al sistema de gestión de gimnasio. La comparación tiene en cuenta el tamaño planteado, los cambios que pueden aparecer en los requisitos y la participación que se espera del administrador del gimnasio.

La selección es una decisión inicial del análisis. Puede cambiar si, al conversar con el cliente, se confirma que no hay disponibilidad para revisar avances o que el alcance es mucho mayor al previsto.

## 2. Características del proyecto que se toman como base

- Aplicación web para apoyar la administración de un gimnasio.
- Primera versión de alcance pequeño a mediano.
- Un aprendiz desarrollará individualmente los productos académicos.
- Los requisitos principales se conocen, pero hay reglas pendientes por confirmar.
- Se espera validar prototipos y decisiones con el administrador al menos una vez por semana; esta disponibilidad aún debe confirmarse.
- Es importante entregar funciones por partes: primero socios y membresías, luego pagos y asistencias, y después clases y reportes.

## 3. Criterios de comparación

Para no elegir una metodología solo por preferencia, se usan cinco criterios relacionados con el proyecto. La ponderación suma 100 %.

| Criterio | Peso | Motivo |
|---|---:|---|
| Adaptación a cambios en requisitos | 25 % | Las reglas de membresías, descuentos y asistencia todavía deben confirmarse. |
| Participación y retroalimentación del usuario | 25 % | El administrador y recepción deben validar que los procesos correspondan al trabajo real. |
| Ajuste a un equipo pequeño | 20 % | Los productos académicos serán elaborados individualmente y el sistema tiene un alcance inicial limitado. |
| Organización y trazabilidad documental | 20 % | La guía exige justificar decisiones y mantener artefactos de análisis verificables. |
| Posibilidad de mostrar avances tempranos | 10 % | Las pantallas de socios, pagos y asistencia se pueden revisar antes de terminar el sistema. |

Escala usada: 1 = bajo ajuste; 2 = limitado; 3 = aceptable; 4 = buen ajuste; 5 = muy buen ajuste. Los puntajes son una valoración del proyecto, no una medición universal de las metodologías.

## 4. Comparación

| Metodología | Cambios 25 % | Usuario 25 % | Equipo pequeño 20 % | Documentación 20 % | Avances tempranos 10 % | Resultado ponderado / 5 |
|---|---:|---:|---:|---:|---:|---:|
| RUP | 3 | 3 | 2 | 5 | 3 | 3,20 |
| Scrum | 5 | 5 | 4 | 3 | 5 | **4,40** |
| XP | 5 | 5 | 4 | 2 | 4 | 4,10 |
| RAD | 4 | 5 | 5 | 2 | 5 | 4,15 |

### RUP

RUP organiza el desarrollo por fases y propone una documentación amplia. Puede servir cuando el proyecto tiene varios componentes, riesgos técnicos importantes y la organización necesita dejar muchas decisiones documentadas. Para esta primera versión puede resultar pesado, porque el equipo académico es pequeño y se necesita comprobar pronto las pantallas y reglas del gimnasio.

### Scrum

Scrum permite organizar el trabajo en iteraciones cortas, mantener una lista priorizada de necesidades y revisar los resultados con el usuario. Encaja con un proyecto en el que las reglas se van a confirmar durante el análisis y se pueden entregar primero los módulos más necesarios.

Como el desarrollo académico lo realiza un aprendiz, no se afirmará que existe un equipo Scrum completo. Se utilizarán sus prácticas de planificación por iteraciones, priorización, revisión y seguimiento, adaptadas a un trabajo individual. El administrador del gimnasio participaría como representante del usuario para validar el resultado cuando esté disponible.

### XP

XP da importancia a la retroalimentación frecuente, las pruebas y la calidad del código. Es una opción útil cuando se puede conversar continuamente con el usuario y hacer cambios pequeños. Algunas prácticas, como la programación en pareja, no se pueden aplicar de la misma manera en un trabajo individual; además, la guía solicita artefactos de análisis que deben documentarse por separado.

### RAD

RAD se apoya en prototipos y ciclos rápidos de construcción. Puede funcionar bien para validar pantallas y flujos de trabajo con recepción y administración. Su principal dificultad en este caso es que depende de una participación activa de los usuarios y, por sí solo, no garantiza el nivel de trazabilidad documental que se necesita para esta entrega.

## 5. Metodología seleccionada

Se selecciona **Scrum adaptado a un proyecto académico individual**, porque obtuvo la mayor valoración en los criterios definidos y permite organizar las funciones por prioridad, revisar avances y corregir requisitos sin esperar a que todo el sistema esté terminado.

La adaptación se aplicará así:

1. Mantener una lista priorizada de requisitos del gimnasio.
2. Dividir el trabajo en iteraciones cortas con un objetivo concreto.
3. Al iniciar cada iteración, seleccionar las funciones que se van a trabajar y definir cómo se comprobarán.
4. Al finalizar, revisar el resultado con el administrador o con el usuario que este designe.
5. Registrar observaciones, cambios aprobados y pendientes.
6. Mantener actualizados el diagrama de casos de uso y la matriz de trazabilidad cuando cambie un requisito.

**Roles en la adaptación:** el aprendiz asume las actividades de análisis y desarrollo; el administrador del gimnasio sería el representante del negocio para priorizar y validar; recepción y entrenadores aportarían información sobre sus procesos. Estos roles están propuestos y deben confirmarse.

## 6. Por qué no se seleccionaron las otras opciones

- **RUP:** ofrece una estructura documental fuerte, pero su nivel de formalidad puede ser excesivo para el alcance inicial y para el tamaño planteado.
- **XP:** aporta buenas prácticas de construcción y pruebas, pero varias de sus prácticas de equipo no se pueden aplicar plenamente en un trabajo individual y no cubre por sí sola la documentación solicitada.
- **RAD:** facilita crear prototipos rápidamente, pero depende de una disponibilidad alta de los usuarios y requiere complementarse con controles de trazabilidad.

## 7. Condición para mantener la selección

La selección se mantiene si el administrador puede revisar los avances con cierta regularidad. Si no puede participar, se debe revisar la decisión y planear más validaciones basadas en documentos, entrevistas programadas o aprobación formal de los requisitos. No se deben dar por aprobadas las reglas del gimnasio sin confirmación.

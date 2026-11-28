# Comparación y selección de metodología de desarrollo

## 1. Propósito

Se comparan RUP, Scrum, XP y RAD para seleccionar una forma de trabajo adecuada al sistema de gestión de gimnasio. La comparación no se hace por moda: se relaciona con las características documentadas en la caracterización, especialmente el tamaño académico individual, la estabilidad media de los requisitos y la disponibilidad del administrador todavía no confirmada.

## 2. Criterios y ponderación

Se utiliza una escala de 1 a 5: 1 significa ajuste bajo y 5 ajuste alto. Los pesos suman 100 %.

| Criterio | Peso | Relación con el proyecto |
|---|---:|---|
| Adaptación a cambios en requisitos | 25 % | Deben confirmarse reglas de planes, descuentos, pagos y asistencias. |
| Participación y retroalimentación del usuario | 25 % | El administrador y recepción deben revisar que los procesos correspondan al gimnasio. |
| Ajuste a equipo pequeño | 20 % | Los productos académicos se realizan individualmente y el alcance inicial es acotado. |
| Organización y trazabilidad documental | 20 % | La guía exige artefactos de análisis coherentes y verificables. |
| Posibilidad de mostrar avances tempranos | 10 % | Los flujos de socios, membresías y pagos pueden revisarse antes de construir el sistema completo. |

## 3. Comparación ponderada

| Metodología | Cambios 25 % | Usuario 25 % | Equipo pequeño 20 % | Documentación 20 % | Avances tempranos 10 % | Total / 5 |
|---|---:|---:|---:|---:|---:|---:|
| RUP | 3 | 3 | 2 | 5 | 3 | 3,20 |
| Scrum | 5 | 5 | 4 | 3 | 5 | **4,40** |
| XP | 5 | 5 | 4 | 2 | 4 | 4,10 |
| RAD | 4 | 5 | 5 | 2 | 5 | 4,15 |

**Cálculo:** total = suma de (calificación × peso) / 100. Por ejemplo, Scrum = (5×25 + 5×25 + 4×20 + 3×20 + 5×10) / 100 = 4,40.

## 4. Análisis de las alternativas

### RUP

RUP organiza el desarrollo por fases y da importancia a los artefactos y a la documentación. Esto ayuda a dejar decisiones registradas, pero puede requerir más formalidad y esfuerzo documental del que necesita una primera versión pequeña. Se podría considerar si el proyecto crece, requiere varios equipos o necesita controles formales más amplios.

### Scrum

Scrum organiza el trabajo en periodos cortos, con una lista priorizada de necesidades y revisión de los resultados. Encaja con los requisitos que aún deben confirmarse y permite trabajar primero las funciones más importantes, por ejemplo socios y membresías. Como el aprendiz desarrolla los productos académicos individualmente, se propone usar prácticas de planificación y revisión inspiradas en Scrum; no se afirma que exista un equipo Scrum completo ni se inventan roles formales que el proyecto no tiene.

### XP

XP enfatiza pruebas frecuentes, cambios pequeños y retroalimentación del usuario. Es útil para mantener la calidad del código cuando ya se está construyendo. Algunas prácticas de equipo, como programación en pareja, no aplican igual a un trabajo académico individual. Además, para esta entrega se requiere justificar de manera explícita los productos de análisis.

### RAD

RAD favorece prototipos rápidos y validación visual. Puede ser útil para revisar formularios de socios, pagos y asistencia con el personal. Su limitación es que depende de que los usuarios participen con frecuencia y debe complementarse con control de requisitos y trazabilidad.

## 5. Selección

Se selecciona **Scrum adaptado a un desarrollo académico individual** por obtener el mayor puntaje (4,40/5) y responder mejor a los cambios probables, la necesidad de retroalimentación y el trabajo por módulos. La selección es una propuesta de organización, no una afirmación de que el gimnasio ya haya adoptado una metodología.

La adaptación se aplicaría así:

1. Mantener una lista priorizada de requisitos del gimnasio.
2. Dividir el trabajo en iteraciones cortas, cada una con un objetivo definido.
3. Elegir al inicio las funciones que se trabajarán y sus criterios de aceptación.
4. Revisar cada resultado con el administrador o con la persona que este designe.
5. Registrar observaciones, decisiones y cambios aprobados.
6. Actualizar los requisitos, el diagrama y la matriz de trazabilidad cuando cambie una función.

## 6. Por qué no se eligieron las otras metodologías

- **RUP:** la documentación es una fortaleza, pero su formalidad puede ser alta para el alcance inicial y un solo aprendiz.
- **XP:** sus prácticas de calidad son valiosas, pero su trabajo en equipo y ciclo de programación no son el centro de esta fase de análisis.
- **RAD:** permite validar prototipos rápido, pero depende de una participación frecuente del administrador y necesita complementarse con mayor trazabilidad.

## 7. Condición para revisar la decisión

Si el administrador no puede revisar avances, o si el alcance pasa a varias sedes y crece de forma importante, se debe revisar la selección. La metodología no se considera definitiva hasta conocer la disponibilidad real de los usuarios.

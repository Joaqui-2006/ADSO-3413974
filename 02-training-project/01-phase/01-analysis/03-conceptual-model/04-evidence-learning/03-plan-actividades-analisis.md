# Plan de actividades de análisis

## 1. Objetivo

Organizar el trabajo necesario para conocer los procesos del gimnasio, definir requisitos, modelar las funciones y revisar que los documentos sean coherentes antes de pasar a diseño.

Las fechas siguientes son **tentativas para una recuperación o reprogramación**. La fecha ordinaria de G1 indicada en la guía fue el 28 de noviembre de 2026 a las 6:00 a. m.; el aprendiz debe consultar al instructor si recibe la entrega después de ese plazo. No se presentan estas fechas como una autorización del instructor.

## 2. Responsables

| Responsable | Función |
|---|---|
| Aprendiz / analista | Organizar entrevistas, redactar requisitos, modelar, mantener la matriz y corregir documentos. |
| Administrador del gimnasio (pendiente de confirmar) | Explicar reglas, priorizar necesidades y validar decisiones de negocio. |
| Recepcionista (pendiente de confirmar) | Explicar registro de socios, planes, pagos y asistencia. |
| Entrenador (pendiente de confirmar) | Explicar programación y participación en el control de asistencia. |

## 3. Actividades programadas

| ID | Actividad | Descripción | Responsable | Fecha tentativa | Duración estimada | Entregable |
|---|---|---|---|---|---:|---|
| A1 | Reconocer el proceso actual | Revisar cómo el gimnasio registra socios, membresías, pagos, asistencias y clases; anotar dificultades y preguntas. | Aprendiz, con información del administrador y recepción | 29/11/2026 | 45 min | Resumen del proceso y preguntas por validar. |
| A2 | Identificar actores y necesidades | Confirmar qué personas usan el sistema y qué acciones necesita cada rol. | Aprendiz | 29/11/2026 | 25 min | Tabla de actores, objetivos y permisos propuestos. |
| A3 | Elaborar requisitos | Redactar y clasificar requisitos funcionales y no funcionales con identificadores y criterios verificables. | Aprendiz | 30/11/2026 | 60 min | Insumo de requisitos v1.1. |
| A4 | Revisar y priorizar requisitos | Comparar la propuesta con los procesos del gimnasio y resolver dudas con el usuario experto. | Aprendiz; administrador por confirmar | 01/12/2026 | 40 min | Lista priorizada y observaciones registradas. |
| A5 | Elaborar diagrama de casos de uso | Dibujar actores, frontera, casos, generalización, include y extend según las reglas de negocio. | Aprendiz | 02/12/2026 | 70 min | Fuente editable Draw.io y exportaciones PNG/SVG. |
| A6 | Construir matriz de trazabilidad | Relacionar cada RF con uno o más casos de uso y comprobar la cobertura en ambos sentidos. | Aprendiz | 03/12/2026 | 35 min | Matriz requisito → caso de uso revisada. |
| A7 | Validar y corregir modelos | Revisar nombres, actores, direcciones de flechas, relaciones y consistencia de IDs; registrar cambios reales. | Aprendiz; revisión del administrador si está disponible | 04/12/2026 | 45 min | Lista de revisión y versión corregida. |
| A8 | Cerrar el producto | Completar README, enlaces, declaración de IA, revisar fuentes y preparar sustentación. | Aprendiz | 04/12/2026 | 30 min | Carpeta G1-P1 lista para revisión. |

## 4. Priorización

| Prioridad | Actividades | Justificación |
|---|---|---|
| Alta | A1, A2, A3 y A4 | Sin conocer el proceso y validar requisitos, el modelo puede representar algo que el gimnasio no necesita. |
| Alta | A5 y A6 | El diagrama y la matriz son artefactos obligatorios y permiten verificar cobertura funcional. |
| Media | A7 y A8 | La revisión final ayuda a corregir inconsistencias y dejar evidencia de autoría y trazabilidad. |

## 5. Seguimiento y cierre

Al terminar cada actividad se debe revisar el entregable y registrar preguntas que dependan del administrador. Una pregunta sin respuesta se deja como pendiente, no se resuelve inventando una regla.

El análisis puede pasar a diseño cuando los actores y el alcance estén validados, los requisitos tengan identificador y criterio de aceptación, el diagrama respete la notación UML, la matriz supere el 90 % de cobertura funcional y los pendientes estén identificados.

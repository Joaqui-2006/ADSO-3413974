# G1 · Producto 1 — Plan de análisis y casos de uso

**Proyecto:** Sistema de gestión de gimnasio  
**Ficha:** 3413974  
**Usuario de GitHub del autor:** @Joaqui-2006  
**Estado:** borrador detallado para revisión y validación

> **Aviso sobre la fecha:** la guía indica como fecha límite el sábado 28 de noviembre de 2026 a las 6:00 a. m. Esta carpeta se está preparando después de esa hora. No se debe asumir que la entrega será aceptada: consulta al instructor si autoriza una recuperación o una entrega posterior.

## 1. Qué contiene esta carpeta

| Archivo | Contenido |
|---|---|
| `00-insumo-requisitos-gimnasio.md` | Alcance inicial, actores, 13 requisitos funcionales, 6 no funcionales y reglas de negocio propuestas. |
| `01-caracterizacion-solucion.md` | Tipo de solución, tamaño, estabilidad de requisitos, disponibilidad del cliente, alcance y riesgos. |
| `02-comparacion-metodologias.md` | Comparación de RUP, Scrum, XP y RAD con criterios relacionados con el proyecto; selección justificada. |
| `03-plan-actividades-analisis.md` | Ocho actividades de análisis con responsable, fecha tentativa y entregable. |
| `04-matriz-trazabilidad.md` | Dieciséis casos de uso, matriz requisito → caso de uso y cálculo de cobertura. |
| `05-diagrama-casos-uso.drawio` | Fuente editable del diagrama para diagrams.net / draw.io. |
| `05-diagrama-casos-uso.svg` | Imagen vectorial del diagrama. |
| `05-diagrama-casos-uso.png` | Imagen del diagrama para insertar en documentos. |
| `06-guia-para-sustentar.md` | Explicación de las decisiones para preparar la sustentación oral. |

## 2. Qué reutilicé de mi trabajo del año

En la revisión del repositorio `Joaqui-2006/ADSO-3413974` no se identificó un SRS, diagrama o modelo del sistema de gestión de gimnasio. Los materiales anteriores encontrados se relacionan con otros ejercicios y proyectos, por lo que no se presentan como documentos base del gimnasio.

| Artefacto | Archivo original | Tratamiento |
|---|---|---|
| Requisitos del gimnasio | No se encontró un documento previo del gimnasio en el repositorio revisado. | Se elaboró un insumo nuevo y se marcó como propuesta pendiente de validar. |
| Caracterización | No se encontró un documento previo del gimnasio. | Se elaboró desde cero con supuestos identificados. |
| Diagrama y matriz | No se encontró un modelo previo del gimnasio. | Se elaboraron a partir de los requisitos propuestos en esta carpeta. |

## 3. Qué se construyó y ajustó en esta versión

| # | Artefacto | Cambio realizado | Evidencia |
|---|---|---|---|
| 1 | Requisitos | Se definieron 13 requisitos funcionales y 6 no funcionales para el alcance inicial de gimnasio. | `00-insumo-requisitos-gimnasio.md` |
| 2 | Metodología | Se compararon cuatro metodologías con cinco criterios ponderados y se justificó Scrum adaptado. | `02-comparacion-metodologias.md` |
| 3 | Casos de uso | Se modelaron actores, frontera, 16 casos de uso, generalización, include y extend. | `05-diagrama-casos-uso.*` |
| 4 | Trazabilidad | Se relacionaron los 13 requisitos funcionales con casos de uso y se calculó una cobertura inicial del 100 %. | `04-matriz-trazabilidad.md` |

**Enlaces a commits:** pendientes. No se han creado commits ni se ha subido esta carpeta al repositorio. Cuando el aprendiz haga cambios propios, debe registrar aquí los enlaces reales; no se deben inventar identificadores de commit.

## 4. Supuestos que deben confirmarse

- Se plantea inicialmente una sola sede.
- El sistema será de uso interno y no tendrá portal de autoservicio para socios en esta primera versión.
- Los roles iniciales son Administrador, Recepcionista y Entrenador.
- Los requisitos y reglas de negocio son propuestas, no acuerdos confirmados por el gimnasio.
- La participación semanal del administrador es un supuesto de planificación.

Antes de presentar el producto como definitivo, se deben validar estos puntos y actualizar los documentos según las respuestas.

## 5. Declaración de autoría y uso de IA

Este paquete es un borrador elaborado con apoyo de ChatGPT para organizar requisitos, comparar metodologías y preparar los artefactos de análisis. El aprendiz debe revisar el contenido, confirmar que representa el gimnasio real, ajustar las decisiones, probar los diagramas y poder explicar cada requisito y relación UML.

La ayuda de IA debe declararse porque la rúbrica lo solicita. El aprendiz es responsable de validar y completar el trabajo y de registrar sus propios cambios y commits.

## 6. Lista de revisión antes de entregar

- [ ] El administrador del gimnasio revisó y confirmó el alcance y las reglas de negocio.
- [ ] Se confirmaron cantidad de sedes, planes, precios, medios de pago y permisos.
- [ ] Los requisitos funcionales y no funcionales representan el proyecto real.
- [ ] Se revisó que el diagrama editable abra correctamente en draw.io.
- [ ] Se comprobó que los nombres de los casos de uso sean verbo + objeto.
- [ ] Se validaron las direcciones de `<<include>>`, `<<extend>>` y la generalización.
- [ ] La matriz se actualizó después de cualquier cambio y mantiene al menos 90 % de cobertura.
- [ ] Se completaron tres ajustes concretos con enlaces reales a commits, si la rúbrica los exige para esta carpeta.
- [ ] Se consultó al instructor por la fecha límite vencida y por la posibilidad de recuperación.
- [ ] Se comprobaron los cambios en GitHub después de hacer push.

## 7. Ruta de entrega

`02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-gestion-gimnasio/`

**Importante:** este ZIP es una previsualización local. Aún no se ha publicado en GitHub.

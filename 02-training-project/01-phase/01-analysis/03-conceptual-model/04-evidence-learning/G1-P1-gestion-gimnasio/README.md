# G1 - Producto 1
## Sistema de gestión de gimnasio

Entrega del producto 1: Plan de análisis y casos de uso.
# G1 · Producto 1 — Plan de análisis y casos de uso

**Proyecto:** Sistema de gestión de gimnasio  
**Ficha:** 3413974  
**Usuario de GitHub:** `@Joaqui-2006`  
**Versión del paquete:** 1.1  
**Carpeta de entrega:** `G1-P1-gestion-gimnasio/`

> Este paquete está preparado para ubicarse en `02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-gestion-gimnasio/`. Los requisitos y reglas de negocio son una propuesta académica; el administrador del gimnasio todavía debe validarlos. No se han inventado confirmaciones, fechas de aprobación ni enlaces de commits.

## 1. Archivos incluidos

| Archivo | Para qué sirve |
|---|---|
| `00-insumo-requisitos-gimnasio.md` | Necesidad, alcance, actores, 16 RF, 7 RNF, reglas y preguntas de validación. |
| `01-caracterizacion-solucion.md` | Tipo de proyecto, tamaño, estabilidad y disponibilidad del usuario experto. |
| `02-comparacion-metodologias.md` | Comparación ponderada de RUP, Scrum, XP y RAD y selección justificada. |
| `03-plan-actividades-analisis.md` | Ocho actividades con responsable, fecha tentativa, duración y entregable. |
| `04-matriz-trazabilidad.md` | Relación de 16 requisitos con 16 casos de uso y revisión inversa. |
| `05-diagrama-casos-uso.drawio` | Fuente editable con cuatro páginas. |
| `05-diagrama-general.svg` / `.png` | Resumen visual del sistema. |
| `05A-acceso-y-generalizacion.svg` / `.png` | Inicio de sesión y generalización de actores. |
| `05B-socios-y-membresias.svg` / `.png` | Registro y administración de socios y membresías. |
| `05C-pagos-y-asistencia.svg` / `.png` | Pago, comprobante, descuento, asistencia y validación. |
| `05D-administracion-clases-reportes.svg` / `.png` | Horarios, entrenadores y reportes. |
| `05-LEEME-DIAGRAMA.md` | Explicación de cada vista y de las relaciones UML. |
| `06-guia-para-sustentar.md` | Preparación para explicar las decisiones del producto. |
| `07-lista-revision.md` | Auto revisión frente a los mínimos del producto. |
| `08-catalogo-casos-uso.md` | Objetivo, precondiciones y flujos de los 16 casos de uso. |

## 2. Reutilización del trabajo del año

En el repositorio personal revisado no se encontró un SRS ni artefactos previos del sistema de gestión de gimnasio. Los trabajos disponibles correspondían a otros ejercicios y proyectos, por lo que no se presentan como base del gimnasio.

| Artefacto | Origen | Tratamiento |
|---|---|---|
| Requisitos del gimnasio | No se encontró una versión previa del proyecto en el repositorio. | Construidos como propuesta inicial. |
| Caracterización y comparación | No se encontró una versión previa del proyecto en el repositorio. | Construidas para esta guía. |
| Diagrama y matriz | No se encontró un modelo previo del gimnasio. | Construidos a partir de los requisitos de esta carpeta. |

No se declaran cambios sobre documentos que no existen. Si el aprendiz cuenta con artefactos del gimnasio por fuera del repositorio, debe agregarlos a la tabla indicando su origen y qué se ajustó.

## 3. Cambios de esta versión frente al borrador anterior

1. Se alinearon los identificadores para mantener 16 requisitos funcionales y 16 casos de uso relacionados.
2. Se incluyó CU-01 Iniciar sesión y se justificó la generalización de Administrador, Recepcionista y Entrenador hacia Personal autorizado.
3. Se documentaron las dos relaciones `«include»` y la relación `«extend»` con la dirección correcta y su condición.
4. Se separaron las vistas por módulo para reducir cruces de líneas y facilitar la lectura.
5. Se corrigieron las afirmaciones del README sobre la ubicación y el estado de publicación: este paquete todavía debe subirse a la subcarpeta indicada.

**Enlaces a commits de estos cambios:** se deben agregar después de que el aprendiz los publique en GitHub. No se inventan hashes ni fechas. La rúbrica solicita trabajo y commits propios en al menos dos días distintos; un único commit no satisface esa condición.

## 4. Supuestos que debe confirmar el gimnasio

- Cantidad de sedes que se manejarán.
- Datos obligatorios de los socios y reglas de duplicados.
- Planes, precios, duraciones y renovaciones.
- Medios de pago y contenido del comprobante.
- Regla de ingreso si la membresía está vencida o hay deuda.
- Permiso de los entrenadores para registrar asistencias.
- Cupos y reglas de programación de clases.
- Promociones, descuentos y quién los autoriza.
- Reportes necesarios y acceso propio para socios.

## 5. Uso de inteligencia artificial

| Herramienta | Uso | Qué debe verificar el aprendiz |
|---|---|---|
| ChatGPT | Apoyo para estructurar y redactar el borrador, mantener consistencia entre requisitos, matriz y casos de uso, y preparar diagramas editables. | Confirmar procesos con el administrador, corregir datos del negocio, abrir y probar el Draw.io, y poder explicar cada relación y decisión. |

## 6. Declaración de autoría

El paquete se preparó con asistencia de IA y contiene una propuesta inicial basada en el proyecto de gestión de gimnasio confirmado por el aprendiz. El aprendiz debe revisarlo, ajustarlo con información real y poder explicar las decisiones. El uso de IA está declarado de forma explícita.

**Usuario de GitHub:** `@Joaqui-2006`  
**Fecha de revisión personal:** completar al revisar  
**Enlaces a commits reales:** completar después de hacer los commits propios.

## 7. Revisión antes de entregar

- [ ] Confirmé el alcance y las reglas con el administrador o dejé constancia de que no fue posible hacerlo.
- [ ] Revisé que los 16 RF y los 16 CU tengan los mismos IDs en todos los archivos.
- [ ] Abrí el `.drawio` en diagrams.net y pude editar las cuatro páginas.
- [ ] Revisé que las flechas `«include»` apunten al caso incluido y `«extend»` apunte al caso base.
- [ ] Revisé la generalización de actores.
- [ ] Abrí cada PNG y SVG para comprobar que se lee sin ampliar excesivamente.
- [ ] Agregué enlaces a commits reales; no inventé historial.
- [ ] Consulté al instructor por la entrega después de la fecha ordinaria.
- [ ] Subí el contenido a esta subcarpeta, no directamente en `04-evidence-learning`.

## 8. Ruta oficial de entrega

`02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-gestion-gimnasio/`

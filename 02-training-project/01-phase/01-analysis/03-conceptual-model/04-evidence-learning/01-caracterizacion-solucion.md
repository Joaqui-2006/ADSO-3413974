# Caracterización de la solución

## 1. Identificación

| Campo | Descripción |
|---|---|
| Nombre del proyecto | Sistema de gestión de gimnasio |
| Tipo de solución | Aplicación web de gestión administrativa y operativa |
| Área | Servicios deportivos y administración de gimnasio |
| Caso de estudio | Registro y seguimiento de socios, membresías, pagos, asistencias y clases |
| Versión del análisis | 0.1 — propuesta inicial |
| Estado | Pendiente de validar con el administrador del gimnasio |

## 2. Necesidad del proyecto

El gimnasio necesita una forma organizada de consultar la información de sus socios y de las actividades que ofrece. El sistema busca facilitar tareas que se repiten en la atención diaria, como registrar personas, revisar la vigencia de una membresía, renovar un plan, registrar pagos y controlar asistencias.

La intención no es crear un sistema contable ni una plataforma de entrenamiento personalizada. La primera versión se concentra en la administración básica del gimnasio y en que el personal encuentre la información sin tener que revisar varios registros por separado.

## 3. Características del proyecto

### 3.1 Tipo y tamaño

Se plantea una aplicación web para uso interno del gimnasio. La primera versión se considera de alcance pequeño a mediano: contiene varios módulos relacionados, pero todos giran alrededor de la operación diaria de una sede.

**Supuesto de trabajo:** para esta entrega académica, el desarrollo y la documentación serán realizados por un aprendiz de manera individual. Esto describe la elaboración de los productos de la guía; no significa que el gimnasio real vaya a operar con una sola persona.

### 3.2 Estabilidad de los requisitos

La estabilidad se considera **media**. Las funciones principales de un gimnasio suelen ser conocidas (socios, planes, pagos y asistencia), por lo que el objetivo general no debería cambiar constantemente. Sin embargo, todavía falta confirmar detalles como los planes, políticas de renovación, descuentos, reglas de ingreso, cupos de clases y reportes.

Por esta razón, los requisitos pueden ajustarse cuando el administrador revise el primer modelo. Se recomienda trabajar por entregas pequeñas y dejar registro de los cambios.

### 3.3 Disponibilidad del cliente o usuario experto

No se ha confirmado la disponibilidad real del propietario o administrador. Para poder organizar el análisis se adopta el siguiente **supuesto por validar**: una reunión corta semanal con el administrador y, cuando sea necesario, consultas puntuales a recepción y a un entrenador.

Si el administrador no puede participar con esa frecuencia, la metodología y las fechas del plan deberán ajustarse para no tomar decisiones sobre reglas del negocio sin aprobación.

### 3.4 Usuarios identificados

| Usuario | Necesidad principal | Funciones relacionadas |
|---|---|---|
| Administrador | Tener control general de la operación | Configurar planes, horarios, entrenadores y consultar reportes |
| Recepcionista | Atender a los socios y mantener sus datos al día | Registrar y consultar socios, membresías, pagos y asistencias |
| Entrenador | Conocer las clases asignadas y apoyar el control de asistencia | Consultar horarios y registrar asistencia, si el gimnasio lo autoriza |

## 4. Alcance de la primera versión

**Incluye:** socios, planes, membresías, renovaciones, pagos, comprobantes, control de asistencia, horarios de clases, asignación de entrenadores y reportes básicos.

**No incluye por ahora:** pasarela de pagos, aplicación móvil, portal de socios, reconocimiento biométrico, inventario, nómina ni contabilidad completa.

Dejar estos puntos por fuera permite concentrar el esfuerzo en las funciones que se necesitan para administrar el día a día. Si el cliente las solicita, se deben registrar como cambios de alcance y evaluar su impacto.

## 5. Condiciones, restricciones y riesgos iniciales

| Tipo | Descripción | Acción propuesta |
|---|---|---|
| Información pendiente | No se han confirmado los datos obligatorios de los socios ni las políticas de membresía. | Validar con recepción y administración antes de cerrar los requisitos. |
| Alcance | Se desconoce si el gimnasio trabaja con una o varias sedes. | Modelar inicialmente una sede y dejar la decisión documentada. |
| Seguridad | El sistema manejará información personal y datos de pagos. | Definir roles, permisos y medidas de protección desde el diseño. |
| Adopción | El personal puede estar acostumbrado a registros manuales. | Probar las pantallas con usuarios del gimnasio antes de cerrar el diseño. |
| Cambios | Los precios, planes y promociones pueden variar. | Permitir que el administrador actualice los planes y mantener registro de cambios. |

## 6. Conclusión de la caracterización

El proyecto es apropiado para un desarrollo iterativo: tiene un grupo definido de usuarios, funciones administrativas relacionadas y varios detalles que deben confirmarse antes de construir el sistema. Un prototipo temprano de registro de socios, membresías y pagos permitirá recibir observaciones del personal y ajustar el alcance con menos retrabajo.

**Pendiente para la versión 1.0:** confirmar el tamaño real del proyecto, la cantidad de sedes, la disponibilidad del administrador y las reglas de negocio. Los valores de esta versión son supuestos de análisis, no declaraciones confirmadas por el gimnasio.

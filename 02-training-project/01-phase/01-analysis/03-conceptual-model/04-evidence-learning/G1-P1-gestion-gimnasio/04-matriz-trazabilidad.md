# Matriz de trazabilidad — requisito funcional a caso de uso

**Proyecto:** Sistema de gestión de gimnasio · **Versión:** 1.1 · **Estado:** propuesta para validar.

## 1. Objetivo

La matriz permite comprobar que cada requisito funcional tenga uno o más casos de uso que lo representen. También se revisa en sentido inverso que cada caso tenga una necesidad que lo justifique.

## 2. Matriz de cobertura

| Requisito | Descripción | Caso(s) de uso | Actor iniciador | Cobertura |
|---|---|---|---|---|
| RF-01 | Iniciar sesión | CU-01 Iniciar sesión | Personal autorizado | Cubierto |
| RF-02 | Registrar socio | CU-02 Registrar socio | Recepcionista | Cubierto |
| RF-03 | Consultar socio | CU-03 Consultar socio | Recepcionista | Cubierto |
| RF-04 | Actualizar datos del socio | CU-04 Actualizar datos del socio | Recepcionista | Cubierto |
| RF-05 | Configurar planes de membresía | CU-05 Configurar planes de membresía | Administrador | Cubierto |
| RF-06 | Registrar membresía | CU-06 Registrar membresía | Recepcionista | Cubierto |
| RF-07 | Renovar membresía | CU-07 Renovar membresía | Recepcionista | Cubierto |
| RF-08 | Registrar pago | CU-08 Registrar pago; CU-09 Emitir comprobante; CU-10 Aplicar descuento (si aplica) | Recepcionista | Cubierto |
| RF-09 | Emitir comprobante | CU-09 Emitir comprobante | CU-08 lo incluye | Cubierto |
| RF-10 | Aplicar descuento | CU-10 Aplicar descuento | Recepcionista, si se cumple la condición | Cubierto |
| RF-11 | Registrar asistencia | CU-11 Registrar asistencia; CU-12 Validar vigencia | Recepcionista o entrenador autorizado | Cubierto |
| RF-12 | Validar vigencia de membresía | CU-12 Validar vigencia de membresía | CU-11 lo incluye | Cubierto |
| RF-13 | Gestionar horarios de clase | CU-13 Gestionar horarios de clase | Administrador | Cubierto |
| RF-14 | Asignar entrenador a clase | CU-14 Asignar entrenador a clase | Administrador | Cubierto |
| RF-15 | Consultar horarios de clase | CU-15 Consultar horarios de clase | Entrenador | Cubierto |
| RF-16 | Generar reportes | CU-16 Generar reportes | Administrador | Cubierto |

## 3. Resultado de cobertura

- Requisitos funcionales propuestos: **16**.
- Requisitos funcionales relacionados con al menos un caso de uso: **16**.
- Requisitos funcionales sin cobertura: **0**.
- Cobertura documental de esta versión: **16 / 16 = 100 %**.

Este porcentaje significa que los requisitos propuestos están vinculados con el modelo. No significa que el software ya esté construido ni que el administrador haya validado los requisitos.

## 4. Revisión inversa: caso de uso a requisito

| Caso de uso | Requisito que lo justifica | Resultado |
|---|---|---|
| CU-01 Iniciar sesión | RF-01 | Justificado |
| CU-02 Registrar socio | RF-02 | Justificado |
| CU-03 Consultar socio | RF-03 | Justificado |
| CU-04 Actualizar datos del socio | RF-04 | Justificado |
| CU-05 Configurar planes de membresía | RF-05 | Justificado |
| CU-06 Registrar membresía | RF-06 | Justificado |
| CU-07 Renovar membresía | RF-07 | Justificado |
| CU-08 Registrar pago | RF-08 | Justificado |
| CU-09 Emitir comprobante | RF-09 | Justificado; comportamiento incluido por CU-08 |
| CU-10 Aplicar descuento | RF-10 | Justificado; extensión condicional de CU-08 |
| CU-11 Registrar asistencia | RF-11 | Justificado |
| CU-12 Validar vigencia de membresía | RF-12 | Justificado; comportamiento incluido por CU-11 |
| CU-13 Gestionar horarios de clase | RF-13 | Justificado |
| CU-14 Asignar entrenador a clase | RF-14 | Justificado |
| CU-15 Consultar horarios de clase | RF-15 | Justificado |
| CU-16 Generar reportes | RF-16 | Justificado |

## 5. Requisitos no funcionales

Los RNF no se representan como óvalos porque son condiciones de calidad del sistema, no objetivos iniciados por una persona.

| RNF | Elementos que afecta | Verificación futura |
|---|---|---|
| RNF-01 Usabilidad | CU-02, CU-03, CU-04, CU-06, CU-07, CU-08 y CU-11 | Prueba de uso con personal. |
| RNF-02 Rendimiento | Consultas de socios y reportes, especialmente CU-03 y CU-16 | Prueba de carga con escenario acordado. |
| RNF-03 Control de acceso | CU-01 y todos los casos restringidos por rol | Matriz de permisos y pruebas de acceso. |
| RNF-04 Protección de datos | Datos consultados en CU-02, CU-03, CU-04, CU-08 y CU-16 | Revisión de permisos y tratamiento de datos. |
| RNF-05 Respaldo y recuperación | Información de todos los módulos | Prueba documentada de restauración. |
| RNF-06 Compatibilidad | Todas las pantallas | Prueba en navegador y tableta. |
| RNF-07 Mantenibilidad | Todos los módulos | Revisión de separación funcional y cambios. |

## 6. Relaciones UML y justificación

1. **CU-08 Registrar pago `«include»` CU-09 Emitir comprobante.** El comprobante forma parte del flujo cuando el pago queda registrado correctamente. La flecha discontinua apunta desde el caso base hacia el caso incluido.
2. **CU-11 Registrar asistencia `«include»` CU-12 Validar vigencia de membresía.** La validación es obligatoria antes de confirmar la asistencia. La flecha apunta desde el caso base hacia el caso incluido.
3. **CU-10 Aplicar descuento `«extend»` CU-08 Registrar pago.** El descuento es opcional y condicionado a una promoción vigente o una autorización. La flecha apunta desde el caso que extiende hacia el caso base. Punto de extensión: antes de confirmar el valor final del pago.
4. **Generalización de actores.** Administrador, Recepcionista y Entrenador especializan a Personal autorizado porque comparten la capacidad de iniciar sesión. Cada rol mantiene asociaciones propias para las funciones que tiene permitidas.

## 7. Control de cambios

Si el administrador confirma o modifica una regla, deben actualizarse juntos el requisito, el catálogo de casos de uso, el diagrama y esta matriz. Los IDs no se deben cambiar de forma aislada.

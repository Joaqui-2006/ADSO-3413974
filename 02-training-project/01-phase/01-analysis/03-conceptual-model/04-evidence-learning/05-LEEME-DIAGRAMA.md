# Cómo leer los diagramas de casos de uso

El archivo editable `05-diagrama-casos-uso.drawio` tiene cuatro páginas que forman un único modelo:

1. **Acceso y generalización:** Administrador, Recepcionista y Entrenador son especializaciones del actor general Personal autorizado. Este actor inicia CU-01 Iniciar sesión.
2. **Socios y membresías:** el recepcionista registra, consulta y actualiza socios, registra y renueva membresías; el administrador configura los planes.
3. **Pagos y asistencia:** recepción registra pagos y asistencias. El entrenador puede registrar asistencia si el gimnasio le concede ese permiso.
4. **Administración, clases y reportes:** el administrador gestiona los horarios, asigna entrenadores y genera reportes; el entrenador consulta su programación.

## Cómo leer las relaciones

- **Asociación:** línea continua entre un actor y un caso de uso. Indica que participa en esa función.
- **`«include»`:** línea discontinua con flecha hacia el caso incluido. CU-08 Registrar pago incluye CU-09 Emitir comprobante; CU-11 Registrar asistencia incluye CU-12 Validar vigencia de membresía.
- **`«extend»`:** línea discontinua con flecha desde el caso que extiende hacia el caso base. CU-10 Aplicar descuento extiende CU-08 Registrar pago, solo cuando hay una promoción vigente o autorización. El punto de extensión es antes de confirmar el valor final.
- **Generalización:** línea con triángulo vacío que apunta al actor general Personal autorizado. Los actores específicos heredan la posibilidad de iniciar sesión.

## Nota

Los permisos del entrenador para registrar asistencia, la obligación de emitir comprobante para cada medio de pago y las condiciones de descuentos deben confirmarse con el gimnasio. Si se modifican, actualiza requisitos, catálogo, diagramas y matriz al mismo tiempo.

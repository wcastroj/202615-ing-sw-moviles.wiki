## 1. Resumen ejecutivo

Durante la tercera iteración (Sprint 3) se implementaron mejoras orientadas a consolidar la optimización de memoria RAM y la gestión de recursos en **Vinyls Android App** sobre las historias de usuario incorporadas o intervenidas en esta fase (**HU05, HU06, HU08 y HU09**) en la rama `feature/optimizacion-memoria-sprint3`. El trabajo se enfocó en la liberación explícita de referencias y adaptadores al destruir las vistas (`onDestroyView()`), la respuesta ante notificaciones de presión de memoria del sistema mediante `ComponentCallbacks2` y Glide, y la reducción de asignaciones temporales en colecciones y formularios.

Todas las modificaciones se realizaron respetando reglas estrictas de no regresión: **no se modificaron pruebas** (`src/test` ni `src/androidTest`) y se conservaron intactas las implementaciones existentes de corrutinas, reglas de Lint y atributos de accesibilidad.

## 2. Contexto y problema identificado

En los flujos del Sprint 3 —creación de álbumes (**HU05**), asociación de pistas (**HU06**), asociación de álbumes a intérpretes mediante selector (**HU08**) y consulta del listado de coleccionistas (**HU09**)— la navegación entre pantallas, el uso de desplegables y la manipulación de listas pueden dejar referencias vivas tras destruir la vista o generar asignaciones evitables.

Se identificaron oportunidades de mejora en los siguientes aspectos:

- Retención de referencias a vistas, adaptadores o callbacks de navegación en `onDestroyView()`.
- Atención a notificaciones de presión de memoria del sistema operativo en los fragmentos intervenidos.
- Reducción de asignaciones repetidas en colecciones y recorridos sin alterar la lógica de corrutinas.
- Preservación de accesibilidad (`contentDescription`, `labelFor`, contrastes y áreas táctiles) y normas de Lint ya consolidadas en el proyecto.

## 3. Objetivos

### 3.1. Objetivo general

Optimizar la gestión de memoria y recursos de **Vinyls Android App** en los flujos del Sprint 3 (**HU05, HU06, HU08 y HU09**), liberando recursos al cerrar vistas y respondiendo a señales de presión de memoria sin comprometer pruebas, corrutinas, Lint ni accesibilidad.

### 3.2. Objetivos específicos

- Liberar referencias a adaptadores, listeners y callbacks de retroceso en `onDestroyView()`.
- Responder a notificaciones de presión de memoria (`onTrimMemory` y `onLowMemory`) mediante `ComponentCallbacks2` y Glide.
- Reducir asignaciones temporales mediante colecciones pre-dimensionadas y recorridos eficientes.
- Mantener sin regresiones las corrutinas, las correcciones de Lint y las mejoras de accesibilidad.
- Conservar intactas las suites de pruebas existentes y la compilación del proyecto.

## 4. Implementación realizada

### 4.1. Liberación de recursos en el ciclo de vida de los Fragments

- **`AlbumCreateFragment.kt` (HU05):** Se implementó `ComponentCallbacks2` (`onTrimMemory` y `onLowMemory`) para liberar o recortar memoria de Glide ante presión del sistema, y en `onDestroyView()` se removió `blockBackWhileSaving` y se limpiaron los adaptadores de `actvGenre` y `actvRecordLabel` antes de liberar `_binding`.
- **`AssociateTrackFragment.kt` (HU06):** Se incorporó `ComponentCallbacks2` (`onTrimMemory` y `onLowMemory`) y se aseguró la remoción de `blockBackWhileSaving` en `onDestroyView()` antes de anular `_binding`.
- **`AssociateAlbumFragment.kt` (HU08):** Se integró la limpieza del adaptador del selector en `onDestroyView()` antes de liberar `_binding`.
- **`CollectorFragment.kt` (HU09):** Se desvinculó el listener de ítems en `onDestroyView()` antes de limpiar `_binding`, manteniendo la construcción de `CatalogItem` con `ArrayList` de capacidad predefinida y `ComponentCallbacks2`.

### 4.2. Widget selector, formularios, ViewModels y repositorios

- **`DropdownListWidget.kt` (HU08):** Se incorporó `clearAdapter()` para desvincular el `ArrayAdapter` y limpiar la selección al destruir el widget, conservando las listas pre-dimensionadas y manteniendo intactas las etiquetas de accesibilidad y `contentDescription`.
- **`AlbumCreateViewModel.kt`, `AssociateTrackViewModel.kt`, `AssociateAlbumViewModel.kt` y `CollectorViewModel.kt`:** Se mantuvo el uso de `AndroidViewModel` con `Application` (evitando retener `Activity` o `Fragment`), la validación con `CharSequence` en `AlbumForm.kt` y `TrackForm.kt`, y las corrutinas con manejo de `CancellationException`.

### 4.3. Adaptación de bitmaps y no regresión

La utilidad
## 1. Resumen ejecutivo

Durante la tercera iteración (Sprint 3) se implementaron mejoras orientadas a consolidar la optimización de memoria RAM y la gestión de recursos en **Vinyls Android App** sobre las historias de usuario incorporadas o intervenidas en esta fase (**HU05, HU06, HU08 y HU09**) en la rama `feature/optimizacion-memoria-sprint3`. El trabajo se enfocó en la liberación explícita de referencias y adaptadores al destruir las vistas (`onDestroyView()`), la respuesta ante notificaciones de presión de memoria del sistema mediante `ComponentCallbacks2` y Glide, y la reducción de asignaciones temporales en colecciones y formularios.


## 2. Contexto y problema identificado

En los flujos del Sprint 3 —creación de álbumes (**HU05**), asociación de pistas (**HU06**), asociación de álbumes a intérpretes mediante selector (**HU08**) y consulta del listado de coleccionistas (**HU09**) la navegación entre pantallas, el uso de desplegables y la manipulación de listas pueden dejar referencias vivas tras destruir la vista o generar asignaciones evitables.

Se identificaron oportunidades de mejora en los siguientes aspectos:

- Retención de referencias a vistas, adaptadores o callbacks de navegación en `onDestroyView()`.
- Atención a notificaciones de presión de memoria del sistema operativo en los fragmentos intervenidos.
- Reducción de asignaciones repetidas en colecciones y recorridos sin alterar la lógica de corrutinas.
- Preservación de accesibilidad (`contentDescription`, `labelFor`, contrastes y áreas táctiles) y normas de Lint ya consolidadas en el proyecto.

## 3. Objetivos

### 3.1. Objetivo general

Optimizar la gestión de memoria y recursos de **Vinyls Android App** en los flujos del Sprint 3 (**HU05, HU06, HU08 y HU09**), liberando recursos al cerrar vistas y respondiendo a señales de presión de memoria.

### 3.2. Objetivos específicos

- Liberar referencias a adaptadores, listeners y callbacks de retroceso en `onDestroyView()`.
- Responder a notificaciones de presión de memoria (`onTrimMemory` y `onLowMemory`) mediante `ComponentCallbacks2` y Glide.
- Reducir asignaciones temporales mediante colecciones pre-dimensionadas y recorridos eficientes.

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

La utilidad `MemoryUtils.kt` evalúa `ActivityManager.getMemoryInfo()` y la proporción de memoria libre del heap (< 20 % o estado de memoria baja) para seleccionar `RGB_565` (aprox. 2 bytes/píxel) frente a `ARGB_8888` (aprox. 4 bytes/píxel); este ahorro corresponde al tamaño del bitmap decodificado y no al consumo total de RAM de la aplicación. 

## 5. Archivos modificados y agregados

La rama `feature/optimizacion-memoria-sprint3` concentra los cambios de esta iteración en los componentes de **HU05, HU06, HU08 y HU09**:

| Estado | Archivo | Propósito principal |
| --- | --- | --- |
| Modificado | `app/src/main/java/com/example/vinyls_application/ui/AlbumCreateFragment.kt` | **HU05:** `ComponentCallbacks2`, limpieza de adaptadores y callback en `onDestroyView()`. |
| Modificado | `app/src/main/java/com/example/vinyls_application/ui/AssociateTrackFragment.kt` | **HU06:** `ComponentCallbacks2` y remoción de callback en `onDestroyView()`. |
| Modificado | `app/src/main/java/com/example/vinyls_application/ui/AssociateAlbumFragment.kt` | **HU08:** Limpieza del adaptador del selector en `onDestroyView()`. |
| Modificado | `app/src/main/java/com/example/vinyls_application/ui/widgets/DropdownListWidget.kt` | **HU08:** Método `clearAdapter()` preservando accesibilidad y recorridos. |
| Modificado | `app/src/main/java/com/example/vinyls_application/ui/CollectorFragment.kt` | **HU09:** Limpieza de listener en `onDestroyView()` y transformación eficiente a `CatalogItem`. |

---

## 6. Evidencia de resultados efectivos (Sprint 3 — V1 vs. V2)

Las capturas se obtuvieron en **Android Studio Profiler** sobre el dispositivo **OPPO CPH2639** en la rama `feature/optimizacion-memoria-sprint3`, reportando aquí los casos donde se evidenció reducción efectiva entre `V1` y `V2`.

### 6.1. Comparativa de Consumo de Memoria Efectiva

| Flujo / Historia de Usuario | Versión Anterior (`V1`) | Versión Optimizada (`V2`) | Diferencia | Reducción (%) |
| :--- | :---: | :---: | :---: | :---: |
| **Agregar Álbum a Artista (HU08)** | 178,5 MB | 159,5 MB | −19,0 MB | −10,6 % |
| **Crear Álbum (HU05)** | 170,0 MB | 163,9 MB | −6,1 MB | −3,6 % |

### 6.2. Análisis Detallado de Resultados Efectivos

#### A. Agregar Álbum a Artista (HU08)

- **Comportamiento:** Reduce el consumo total en **19,0 MB (−10,6 %)**, pasando de **178,5 MB** en `HU08_V1.jpg` a **159,5 MB** en `HU08_V2_2.jpg`.
- **Causa técnica:** La memoria nativa disminuyó de **92,6 MB** a **77,0 MB** (**−15,6 MB**), favorecida por la limpieza explícita del adaptador del `DropdownListWidget` en `onDestroyView()` y la liberación de referencias asociadas al selector al salir de la pantalla.
- **Evidencia visual:** 

`HU08_V1.jpg:` 

<img width="auto" height="auto" alt="HU08_V1" src="https://github.com/user-attachments/assets/2ff1be76-a657-4cb6-8717-37c2dd100b25" />

`HU08_V2_2.jpg:`
<img width="auto" height="auto" alt="HU08_V2" src="https://github.com/user-attachments/assets/85452558-80fe-425c-ae2f-fafff697f7df" />


#### B. Crear Álbum (HU05)

- **Comportamiento:** Registra una reducción de **6,1 MB (−3,6 %)** en memoria total, pasando de **170,0 MB** en `HU05_V1.jpg` a **163,9 MB** en `HU05_V2_2.jpg`.
- **Causa técnica:** La limpieza de adaptadores de desplegables y la remoción de `blockBackWhileSaving` en `onDestroyView()`, junto con la respuesta ante `ComponentCallbacks2`, evitan retenciones innecesarias tras el ciclo de vida de la vista.
- **Evidencia visual:** 

`HU05_V1.jpg:` 
<img width="auto" height="auto" alt="HU05_V1" src="https://github.com/user-attachments/assets/a6349a7e-93da-4238-821f-a72db7b6a5ed" />

`HU05_V2_2.jpg:`
<img width="auto" height="auto" alt="HU05_V2" src="https://github.com/user-attachments/assets/33b73a43-036d-4825-b0bf-e4a5485b23fc" />


### 6.3. Análisis de Heap Dump Efectivo

El análisis de *Heap Dumps* filtrados por `Bitmap` en el *Profiler* de Android Studio confirma reducciones puntuales y **0 leaks / 0 duplicates** en las capturas comparadas:

`HU08_V1_BITMAP.jpg:`

<img width="auto" height="auto" alt="HU08_V1_BITMAP" src="https://github.com/user-attachments/assets/2cd5ce4f-9dae-4b18-8468-384ad8eecb74" />

`HU08_V2_BITMAP.jpg:`

<img width="auto" height="auto" alt="HU08_V2_BITMAP" src="https://github.com/user-attachments/assets/969afbc7-7b3a-4e05-adcd-9f680a26aa9f" />


- **HU08 (`HU08_V1_BITMAP.jpg` vs. `HU08_V2_BITMAP.jpg`):** El conteo total pasó de **190** a **186** objetos (**−4 objetos**), el *Native Size* bajó de **17.311.005 bytes** a **17.236.025 bytes** (**−74.980 bytes**) y el *Retained Size* pasó de **3.301.430 bytes** a **3.301.192 bytes** (**−238 bytes**), con **0 leaks** y **0 duplicates**.

`HU05_V1_BITMAP.jpg:`
<img width="auto" height="auto" alt="HU05_V1_BITMAP" src="https://github.com/user-attachments/assets/a6793c37-679d-492c-aa18-adb087d3da44" />


`HU05_V2_BITMAP.jpg:`
<img width="auto" height="auto" alt="HU05_V2_BITMAP" src="https://github.com/user-attachments/assets/0717d8d1-ce30-48bd-8b3e-880b55273086" />

- **HU05 (`HU05_V1_BITMAP.jpg` vs. `HU05_V2_BITMAP.jpg`):** El conteo total pasó de **214** a **198** objetos (**−16 objetos**) y el *Retained Size* bajó de **3.659.751 bytes** a **3.655.703 bytes** (**−4.048 bytes**), manteniendo **0 leaks** y **0 duplicates**.

## 7. Conclusiones

La tercera iteración permitió aplicar optimizaciones de memoria focalizadas en los flujos del Sprint 3 (**HU05, HU06, HU08 y HU09**) en la rama `feature/optimizacion-memoria-sprint3`, logrando reducciones medibles de RAM y de objetos/tamaño retenido en *Heap Dump* en **HU08** y **HU05**, sin fugas ni duplicados detectados en las instantáneas analizadas.
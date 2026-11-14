## 1. Resumen ejecutivo

Durante la segunda iteración se implementaron mejoras orientadas a
optimizar el uso de memoria RAM y la gestión de recursos en Vinyls
Android App. El trabajo se concentró principalmente en el manejo de
imágenes con Glide, la liberación de recursos cuando las vistas dejan de
utilizarse, la actualización eficiente de listas mediante `ListAdapter`
y `DiffUtil`, la reutilización de componentes visuales y la respuesta de
la aplicación ante condiciones de baja memoria.

También se incorporó LeakCanary como herramienta de apoyo para detectar
posibles fugas de memoria durante el desarrollo y se habilitaron la
reducción de código y la eliminación de recursos no utilizados en la
configuración de compilación para producción.

## 2. Contexto y problema identificado

La aplicación presenta pantallas de catálogo y detalle que trabajan con
imágenes, listas de álbumes, comentarios y componentes visuales
dinámicos. En este tipo de interfaces, una gestión inadecuada del ciclo
de vida de las vistas y de los recursos puede generar asignaciones
innecesarias, retención de bitmaps, recreación frecuente de componentes
y un mayor trabajo del recolector de basura.

Se identificaron oportunidades de mejora en los siguientes aspectos:

-   Carga y liberación de imágenes asociadas a tarjetas y vistas de
    detalle.
-   Actualización de listas completas cuando solo cambia una parte de su
    contenido.
-   Creación repetida de vistas dinámicas.
-   Respuesta de la aplicación ante notificaciones del sistema
    relacionadas con presión de memoria.
-   Retención de contextos y recursos asociados a servicios de red.
-   Detección temprana de posibles fugas de memoria durante el
    desarrollo.

## 3. Objetivos

### 3.1. Objetivo general

Optimizar la gestión de memoria y recursos de Vinyls Android App
mediante ajustes en la carga de imágenes, actualización de listas,
reutilización de vistas y atención a las señales de presión de memoria
del sistema operativo.

### 3.2. Objetivos específicos

-   Reducir asignaciones y recreaciones innecesarias de componentes
    visuales.
-   Liberar referencias a imágenes cuando las vistas ya no las
    necesitan.
-   Actualizar listas de forma diferencial, evitando refrescos completos
    innecesarios.
-   Adaptar el formato de los bitmaps a las condiciones de memoria
    disponibles.
-   Incorporar mecanismos para responder a notificaciones de baja
    memoria.
-   Facilitar la detección de posibles fugas de memoria en el entorno de
    desarrollo.
-   Mantener la estabilidad funcional mediante pruebas unitarias y
    compilación del proyecto.

## 4. Implementación realizada

### 4.1. Herramientas de diagnóstico y configuración de compilación

Se incorporó LeakCanary como dependencia de desarrollo para facilitar la
identificación de posibles fugas de memoria durante la ejecución de la
aplicación en modo debug.

En la configuración de compilación para release se habilitaron:

-   `minifyEnabled`: permite reducir y optimizar el código mediante R8.
-   `shrinkResources`: permite eliminar recursos que no se utilizan.

Adicionalmente, se actualizaron las reglas de `proguard-rules.pro` para
conservar los elementos que requieren reflexión o que son utilizados por
bibliotecas y procesos de serialización, incluyendo configuraciones
relacionadas con Volley, Glide y los modelos JSON.

Estas medidas buscan reducir el tamaño del artefacto de producción y
evitar que la optimización elimine clases o miembros necesarios en
tiempo de ejecución.

### 4.2. Utilidad centralizada para evaluar la memoria

Se creó `MemoryUtils.kt` para centralizar la consulta del estado de
memoria del dispositivo y apoyar la selección del formato de bitmap
utilizado en la carga de imágenes.

La utilidad consulta información del sistema mediante
`ActivityManager.getMemoryInfo()` y considera también la relación entre
memoria libre y memoria máxima del heap de la aplicación.

Con base en estas condiciones, se selecciona una configuración de
imagen:

-   `RGB_565` cuando se identifica una condición de memoria limitada o
    una proporción de heap libre inferior al umbral definido del 20 %.
-   `ARGB_8888` cuando las condiciones de memoria permiten priorizar una
    mayor fidelidad de color.

`RGB_565` utiliza aproximadamente 2 bytes por píxel, mientras que
`ARGB_8888` utiliza aproximadamente 4 bytes por píxel. Por tanto, para
un bitmap de las mismas dimensiones, RGB_565 puede requerir
aproximadamente la mitad de memoria, con el compromiso de una menor
profundidad de color. Este ahorro corresponde al bitmap, no al consumo
total de RAM de la aplicación.

### 4.3. Optimización de carga y liberación de imágenes

Se ajustó el uso de Glide en `BindingAdapters.kt`,
`CatalogCardWidget.kt` y `DetailCardWidget.kt`.

Los cambios contemplan:

-   Selección del formato del bitmap de acuerdo con el estado de
    memoria.
-   Uso de transformaciones como `centerCrop` cuando corresponde a la
    presentación de las imágenes.
-   Configuración de caché en disco mediante `DiskCacheStrategy.ALL`.
-   Limpieza de imágenes cuando la vista deja de tener una portada
    asociada.
-   Liberación explícita de recursos de imagen cuando una tarjeta es
    reciclada.

En particular, `CatalogCardWidget.kt` incorpora `clearCover()` para
limpiar la imagen asociada a la tarjeta. Esta operación se utiliza desde
el ciclo de reciclaje del adaptador, evitando que una vista reutilizada
conserve innecesariamente la referencia a la imagen anterior.

En `DetailCardWidget.kt` también se contempla la limpieza de la imagen
cuando la portada recibida es nula.

### 4.4. Respuesta ante presión de memoria del sistema

Se actualizó `MainActivity.kt` para implementar `ComponentCallbacks2` y
atender las notificaciones del sistema relacionadas con el estado de
memoria.

La implementación contempla los métodos:

-   `onTrimMemory()`: permite reaccionar a diferentes niveles de presión
    de memoria. Según el nivel recibido, se solicita a Glide ajustar o
    liberar recursos de memoria; para condiciones críticas también se
    limpian las cachés de memoria de Glide y Volley.
-   `onLowMemory()`: ejecuta acciones de liberación cuando el sistema
    notifica una condición de memoria baja.

También se incorporaron mecanismos de respuesta en `AlbumFragment.kt`,
`AlbumDetailFragment.kt` y `PerformerFragment.kt`, orientados a liberar
la caché de memoria de imágenes cuando el sistema lo solicita.

Estas acciones permiten que la aplicación coopere con el sistema
operativo cuando los recursos disponibles son limitados.

### 4.5. Optimización de servicios de red

En `NetworkServiceAdapter.kt` se ajustó el uso del contexto para
trabajar con `applicationContext`, evitando mantener una referencia
innecesaria a una instancia de Activity.

Además, se incorporó `clearCache()` para permitir la limpieza de la
caché de Volley cuando se requiere liberar recursos.

El objetivo es reducir el riesgo de retener componentes asociados al
ciclo de vida de una pantalla y disponer de un mecanismo explícito para
administrar la caché de solicitudes.

### 4.6. Actualización eficiente de listas con ListAdapter y DiffUtil

Se migraron los adaptadores de catálogo y álbumes relacionados a
`ListAdapter`, utilizando `DiffUtil` para identificar los elementos que
cambiaron entre una lista anterior y una nueva.

**CatalogListWidget.kt**

-   Se reemplazó el adaptador anterior por una implementación basada en
    `ListAdapter`.
-   Se definieron criterios para comparar la identidad y el contenido de
    los elementos.
-   Se utiliza `submitList()` para enviar nuevas listas.
-   Los listeners se configuran una sola vez al crear el `ViewHolder`.
-   En `onViewRecycled()` se ejecuta `clearCover()` para liberar la
    imagen de la tarjeta reciclada.

**RelatedAlbumsAdapter.kt**

-   Se migró a `ListAdapter`.
-   Se utiliza el identificador del álbum para determinar la identidad
    del elemento.
-   Se compara el contenido del modelo para identificar cambios.
-   Se aprovecha la actualización diferencial de RecyclerView.

Con este enfoque, la interfaz evita reconstruir o actualizar
indiscriminadamente todos los elementos cuando solo se modifican algunos
registros.

### 4.7. Reutilización de vistas dinámicas

Se optimizaron `SummaryListWidget.kt` y `CommentsListWidget.kt` para
reutilizar componentes visuales existentes.

En `SummaryListWidget.kt` se ajustó la gestión de vistas secundarias
para reutilizarlas cuando es posible, en lugar de eliminar todos los
componentes y volver a crearlos en cada actualización.

En `CommentsListWidget.kt` se modificó la construcción de la lista de
comentarios para aprovechar las tarjetas existentes y reducir la
creación repetida de vistas.

Estas modificaciones buscan disminuir las asignaciones de objetos
asociadas a la actualización de las interfaces.

### 4.8. Optimización de recorridos y construcción de colecciones

En `AlbumFragment.kt`, `AlbumDetailFragment.kt` y `PerformerFragment.kt`
se ajustaron algunos recorridos de colecciones para evitar operaciones
intermedias innecesarias.

Entre las medidas aplicadas se encuentran:

-   Uso de recorridos indexados cuando resulta adecuado.
-   Construcción de colecciones en un solo recorrido cuando la lógica lo
    permite.
-   Inicialización de colecciones con capacidad prevista cuando se
    conoce o estima su tamaño.

El propósito es reducir objetos temporales y evitar recorridos
adicionales sin modificar el resultado funcional esperado.

## 5. Archivos modificados y agregados

La comparación de la rama `feature/optimizacion-memoria-v2` con
`origin/develop` identificó los siguientes archivos:

 | Estado | Archivo | Propósito principal |
|---|---|---|
| Modificado | `app/build.gradle` | Incorporación de LeakCanary y configuración de optimización para release. |
| Modificado | `app/proguard-rules.pro` | Reglas de conservación para clases y miembros requeridos en ejecución. |
| Modificado | `adapters/BindingAdapters.kt` | Ajustes en la carga de imágenes con Glide. |
| Modificado | `network/NetworkServiceAdapter.kt` | Uso de `applicationContext` y limpieza de caché de Volley. |
| Modificado | `ui/AlbumDetailFragment.kt` | Gestión de memoria y optimización de recorridos. |
| Modificado | `ui/AlbumFragment.kt` | Gestión de memoria y optimización de recorridos. |
| Modificado | `ui/MainActivity.kt` | Atención a notificaciones de presión de memoria. |
| Modificado | `ui/PerformerFragment.kt` | Gestión de memoria y construcción eficiente de colecciones. |
| Modificado | `ui/adapters/RelatedAlbumsAdapter.kt` | Migración a `ListAdapter` y `DiffUtil`. |
| Modificado | `ui/widgets/CatalogCardWidget.kt` | Optimización y liberación de imágenes. |
| Modificado | `ui/widgets/CatalogListWidget.kt` | Actualización diferencial y reciclaje de tarjetas. |
| Modificado | `ui/widgets/CommentsListWidget.kt` | Reutilización de tarjetas de comentarios. |
| Modificado | `ui/widgets/DetailCardWidget.kt` | Limpieza explícita de imágenes. |
| Modificado | `ui/widgets/SummaryListWidget.kt` | Reutilización de vistas dinámicas. |
| Agregado | `utils/MemoryUtils.kt` | Consulta del estado de memoria y selección del formato de bitmap. |
| Modificado | `ui/widgets/CatalogListWidgetTest.kt` | Ajustes de sincronización para pruebas con `ListAdapter` y Robolectric. |

------------------------------------------------------------------------

## 6. Evidencia de algunos resultados

### 6.1. Comparativa de Consumo de Memoria en los Flujos Optimizados

| Flujo / Historia de Usuario | Versión Anterior (Antes) | Versión Optimizada (Después) | Diferencia | Reducción (%) |
| :--- | :---: | :---: | :---: | :---: |
| **Catálogo de Álbumes (HU01)** | 93,9 MB | 84,0 MB | −9,9 MB | −10,5 % |
| **Comentar Álbum (HU07)** | 74,8 MB | 72,4 MB | −2,4 MB | −3,2 % |

## 6.2. Análisis Detallado de Resultados

#### A. Catálogo de Álbumes (HU01)
* **Comportamiento:** Presenta la mejora más significativa de toda la aplicación, reduciendo su consumo total en **9,9 MB (−10,5 %)**.
* **Causa técnica:** Esta disminución proviene principalmente de la **memoria nativa**, la cual pasó de **45,0 MB a 35,5 MB**. Al ser la vista con mayor densidad de imágenes simultáneas (portadas de discos en formato de cuadrícula), la implementación del formato de decodificación adaptable `PREFER_RGB_565` y la limpieza de caché en `onTrimMemory` optimizaron drásticamente el espacio reservado para los Bitmaps.
* **Evidencia visual:** 

**V1-1:**

<img width="auto" height="auto" alt="V1-1" src="https://github.com/user-attachments/assets/e1ec06a1-ec5d-4ebb-8640-b83d938eefad" /> 


**V2-1:**

<img width="auto" height="auto" alt="V2-1" src="https://github.com/user-attachments/assets/25e308c8-dafa-4d6a-890a-45c889714483" />


  * En la captura **`V1-1.jpg`** (versión inicial), el consumo total en el catálogo alcanza los **93,9 MB** (con 45,0 MB en memoria nativa).
  * En la captura **`V2-1.jpg`** (versión optimizada), el consumo desciende a **84,0 MB** (con 35,5 MB en memoria nativa).

#### B. Pantalla de Comentarios (HU07)
* **Comportamiento:** Registra una reducción adicional de **2,4 MB (−3,2 %)**, pasando de 74,8 MB a 72,4 MB.
* **Causa técnica:** Aunque es un flujo más acotado, la reutilización de widgets de comentarios y la correcta liberación de referencias del formulario impidieron acumulaciones innecesarias de objetos en el heap durante la inserción de valoraciones.
* **Evidencia visual:** 

**V1-5:**

<img width="auto" height="auto" alt="V1-5" src="https://github.com/user-attachments/assets/1381d818-044f-468c-9100-01e1598dd74f" />


**V2-5:**

<img width="auto" height="auto" alt="V2-5" src="https://github.com/user-attachments/assets/8d1f0e40-58d5-412f-b7c8-8e9c852cad22" />

  * La captura **`V1-5.jpg`** muestra el estado base de la pantalla de comentarios con **74,8 MB**.
  * La captura **`V2-5.jpg`** refleja el consumo optimizado de **72,4 MB**.

### 6.3. Análisis de Memoria Profunda (Heap Dump)

El análisis de las instantáneas de memoria (*Heap Dumps*) ejecutadas mediante el *Profiler* de Android Studio confirma la eficiencia en la gestión de objetos gráficos:

* **Bitmaps Activos:** Los Bitmaps directamente referenciados en uso se mantienen en un rango óptimo y controlado (**4,49 MB** en la versión inicial frente a **3,98 MB** en la versión optimizada).
* **Gestión de Recursos Huérfanos:** La diferencia radica en la liberación proactiva de objetos. En la versión anterior se acumulaban hasta **19,37 MB** distribuidos en `Bitmaps` sin referencias activas pendientes de recolección, mientras que la nueva implementación purga los recursos de manera inmediata al reciclar celdas de adaptadores y cambiar de fragmentos.
* **Evidencia visual:**

**V1-7:**

<img width="auto" height="auto" alt="V1-7" src="https://github.com/user-attachments/assets/001cc4ad-7436-453e-a4aa-4c1cb7c78fe7" />


**V2-7:**

<img width="auto" height="auto" alt="V2-7" src="https://github.com/user-attachments/assets/c5e68911-1dc3-4722-b34f-1905627590b2" />


  * **`V1-7.jpg`** (Heap Dump versión anterior): Muestra una mayor retención de objetos y tamaños nativos distribuidos en memoria.
  * **`V2-7.jpg`** (Heap Dump versión optimizada): Muestra un conteo limpio y acotado de instancias de `Bitmap` (con un tamaño nativo total de **3.978.707 bytes**), evidenciando la ausencia de fugas y un recolector de basura (*GC*) operando de forma eficiente.

## 7. Conclusiones

La iteración permitió implementar un conjunto de mejoras enfocadas en la
gestión de memoria y recursos de Vinyls Android App. Las acciones
principales se concentraron en liberar imágenes cuando dejan de
utilizarse, actualizar listas de manera diferencial, reutilizar vistas,
optimizar recorridos de colecciones y responder a las notificaciones de
presión de memoria del sistema operativo.

La incorporación de LeakCanary aporta una herramienta para detectar
posibles fugas durante el desarrollo, mientras que la configuración de
R8 y `shrinkResources` prepara la variante release para reducir código y
recursos no utilizados.


------------------------------------------------------------------------

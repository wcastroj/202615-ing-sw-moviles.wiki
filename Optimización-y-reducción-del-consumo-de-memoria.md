# Reporte técnico: Optimización de memoria y gestión de recursos

------------------------------------------------------------------------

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

Las modificaciones fueron verificadas mediante pruebas unitarias y la
compilación de la variante debug. Aunque las pruebas funcionales y de
compilación fueron satisfactorias, no se cuenta todavía con mediciones
comparativas de consumo de memoria antes y después de los cambios. Por
esta razón, el resultado se presenta como una optimización técnica
implementada y validada funcionalmente, no como una reducción porcentual
de RAM ya cuantificada.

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

  ---------------------------------------------------------------------------------------
  Estado                  Archivo                                 Propósito principal
  ----------------------- --------------------------------------- -----------------------
  Modificado              `app/build.gradle`                      Incorporación de
                                                                  LeakCanary y
                                                                  configuración de
                                                                  optimización para
                                                                  release.

  Modificado              `app/proguard-rules.pro`                Reglas de conservación
                                                                  para clases y miembros
                                                                  requeridos en
                                                                  ejecución.

  Modificado              `adapters/BindingAdapters.kt`           Ajustes en la carga de
                                                                  imágenes con Glide.

  Modificado              `network/NetworkServiceAdapter.kt`      Uso de
                                                                  `applicationContext` y
                                                                  limpieza de caché de
                                                                  Volley.

  Modificado              `ui/AlbumDetailFragment.kt`             Gestión de memoria y
                                                                  optimización de
                                                                  recorridos.

  Modificado              `ui/AlbumFragment.kt`                   Gestión de memoria y
                                                                  optimización de
                                                                  recorridos.

  Modificado              `ui/MainActivity.kt`                    Atención a
                                                                  notificaciones de
                                                                  presión de memoria.

  Modificado              `ui/PerformerFragment.kt`               Gestión de memoria y
                                                                  construcción eficiente
                                                                  de colecciones.

  Modificado              `ui/adapters/RelatedAlbumsAdapter.kt`   Migración a
                                                                  `ListAdapter` y
                                                                  `DiffUtil`.

  Modificado              `ui/widgets/CatalogCardWidget.kt`       Optimización y
                                                                  liberación de imágenes.

  Modificado              `ui/widgets/CatalogListWidget.kt`       Actualización
                                                                  diferencial y reciclaje
                                                                  de tarjetas.

  Modificado              `ui/widgets/CommentsListWidget.kt`      Reutilización de
                                                                  tarjetas de
                                                                  comentarios.

  Modificado              `ui/widgets/DetailCardWidget.kt`        Limpieza explícita de
                                                                  imágenes.

  Modificado              `ui/widgets/SummaryListWidget.kt`       Reutilización de vistas
                                                                  dinámicas.

  Agregado                `utils/MemoryUtils.kt`                  Consulta del estado de
                                                                  memoria y selección del
                                                                  formato de bitmap.

  Modificado              `ui/widgets/CatalogListWidgetTest.kt`   Ajustes de
                                                                  sincronización para
                                                                  pruebas con
                                                                  `ListAdapter` y
                                                                  Robolectric.
  ---------------------------------------------------------------------------------------

## 6. Conclusiones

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

Los resultados de las pruebas reportadas y la compilación debug indican
que los cambios verificados mantienen el comportamiento esperado. Sin
embargo, para determinar el impacto real sobre el consumo total de
memoria es necesario complementar estas verificaciones con mediciones
comparativas mediante Android Studio Memory Profiler.

En consecuencia, el trabajo deja una base técnica para una gestión más
eficiente de los recursos de la aplicación y establece actividades
concretas para medir y continuar mejorando su desempeño.

------------------------------------------------------------------------

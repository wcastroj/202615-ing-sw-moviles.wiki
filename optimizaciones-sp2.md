# Micro-optimizaciones del sprint con control de Lint

## Control de Lint durante el sprint

En este sprint el objetivo fue que cada historia de usuario se integrara **sin aumentar los hallazgos de Lint**. Después de cada commit fusionado en `develop` se ejecutó `./gradlew lintDebug` con la configuración del proyecto (`app/lint.xml`, `abortOnError true` y la línea base `app/lint-baseline.xml`).

| Momento | Commit | Errores | Advertencias | Cambio |
| :--- | :---: | :---: | :---: | :--- |
| Inicio del sprint (release) | `104c94f` (#138) | 0 | 3 | Punto de partida: 3 versiones de dependencias |
| HU05 – Crear álbum | `56febaa` (#139) | 0 | 3 | Sin cambio |
| HU08 – Asociar álbum a artista | `d0a6eee` (#140) | 0 | 5 | +2 `UnusedResources` (textos sin uso) |
| HU06 – Asociar track a álbum | `6d523ad` (#152) | 0 | 5 | Sin cambio |
| HU09 – Listar coleccionistas | `ccdc5b4` (#151) | 0 | 5 | Sin cambio |
| HU06 – Pruebas y limpieza de Lint | `034e87a` (#155) | 0 | **0** | −5: se eliminaron recursos y código sin uso; las versiones de dependencias pasaron a la línea base |
| Ajuste de pruebas E2E | `972f574` (#156) | 0 | 4 | +4 `UnusedResources`: se reintrodujeron 4 textos eliminados en #155 |
| HU08 – Accesibilidad del selector | `a1a707d` (#172) | 0 | 5 | +1 `LabelFor` |
| Pruebas contra el backend | `851087d` (#173) | 0 | 5 | Sin cambio (solo pruebas) |

**Notas sobre la medición**
- **Línea base:** hasta #152 filtraba 28 advertencias heredadas. Desde #155 filtra 26: se quitaron las que ya estaban corregidas y se agregaron las de versiones de dependencias.
- **Dependencias:** que estas advertencias pasaran a la línea base significa que se aceptan conscientemente, no que se hayan actualizado. La única dependencia que se actualizó fue Robolectric, de 4.17 a 4.18.1.
- **Reproducibilidad:** la regla `NewerVersionAvailable` consulta los repositorios de Maven y depende de la caché local. En un clon nuevo puede mostrar avisos de versiones que no tienen relación con el código. Por eso las mediciones de cada tramo se hicieron en un mismo entorno.

---

## Micro-optimizaciones por historia

Las rutas son relativas a `app/src/main/java/com/example/vinyls_application/`, salvo las de recursos (`app/src/main/res/`). Las líneas corresponden a `develop` en el commit `851087d`.

### HU05 – Crear álbum · commit `56febaa` (#139)

| Micro-optimización | Ubicación | Beneficio |
| :--- | :--- | :--- |
| Errores de validación como `enum`: validar no crea objetos | `utils/AlbumForm.kt:13` | La validación corre con cada tecla sin generar basura para el recolector |
| Validación sobre `CharSequence`, sin `toString()` por tecla | `utils/AlbumForm.kt:41-55` | No se crea un `String` en cada cambio del campo |
| `trim()` solo cuando el texto ya supera el límite | `utils/AlbumForm.kt:73` | Se evita copiar el texto en el caso común |
| Expresión regular del cover compilada una sola vez | `utils/AlbumForm.kt:39` | No se recompila el patrón en cada validación |
| `LiveData` se publica solo si el error del campo cambió | `viewmodels/AlbumCreateViewModel.kt:41-69` | Menos notificaciones a la UI y menos copias del estado |
| Solo se redibujan los campos cuyo error cambió | `ui/AlbumCreateFragment.kt:43`, `:113-121` | Menos invalidaciones y `requestLayout` |
| Listas de género y disquera calculadas una vez | `models/Genre.kt:12`, `models/RecordLabel.kt:13` | La lista se reutiliza en cada apertura del formulario |
| El formulario no muestra la portada | `ui/AlbumCreateFragment.kt:34` | No carga ningún bitmap en memoria |
| Liberación al destruir la vista: listeners del selector de fecha, estado dibujado y binding | `ui/AlbumCreateFragment.kt:103-107` | Evita fugas de la vista y del fragment |
| Listeners y adaptadores se registran después de restaurar el estado | `ui/AlbumCreateFragment.kt:90-100` | No se repite validación al rotar y las listas no quedan filtradas |
| `errorEnabled` reserva el espacio del mensaje de error | `res/values/themes.xml:63-84` | El formulario no se re-acomoda (relayout) al mostrar un error |
| `POST /albums` sin reintentos | `network/NetworkServiceAdapter.kt:305-306`, `:339` | No se duplica el álbum ni se gasta red si la respuesta tarda |
| Protección contra doble toque al guardar y al abrir el selector de fecha | `viewmodels/AlbumCreateViewModel.kt:77`, `ui/AlbumCreateFragment.kt:220` | Una sola petición y un solo diálogo |
| Corrutina en `viewModelScope`, que propaga la cancelación | `viewmodels/AlbumCreateViewModel.kt:84-88` | La petición se cancela si se destruye el ViewModel |
| La lista se recarga solo cuando se creó un álbum | `ui/AlbumFragment.kt:83-87`, `viewmodels/AlbumViewModel.kt:53` | Sin peticiones innecesarias al volver al catálogo |

### HU08 – Asociar álbum a artista · commit `d0a6eee` (#140)

| Micro-optimización | Ubicación | Beneficio |
| :--- | :--- | :--- |
| Filtrado de álbumes fuera del hilo principal (`withContext(adapter.dispatcher)`) | `viewmodels/AssociateAlbumViewModel.kt:56-69` | La UI no se bloquea con listas grandes |
| `HashSet` con capacidad inicial para los álbumes ya asociados | `viewmodels/AssociateAlbumViewModel.kt:57` | Búsqueda O(1): el filtro es O(n + m) en vez de O(n × m) |
| Bucles por índice, sin iteradores | `viewmodels/AssociateAlbumViewModel.kt:58`, `:63`; `ui/AssociateAlbumFragment.kt:99`; `ui/widgets/DropdownListWidget.kt:70`, `:86` | No se crea un `Iterator` por recorrido |
| Listas con capacidad inicial | `ui/AssociateAlbumFragment.kt:98`; `ui/widgets/DropdownListWidget.kt:69`, `:85` | Sin redimensionamientos internos del arreglo |
| El adaptador del desplegable se restaura después del estado | `ui/AssociateAlbumFragment.kt:132-134`; `ui/widgets/DropdownListWidget.kt:83` | La lista no queda filtrada tras rotar |
| Binding liberado en `onDestroyView` | `ui/AssociateAlbumFragment.kt:137-139` | Evita fugas de la vista |

### HU06 – Asociar track a álbum · commit `6d523ad` (#152)

| Micro-optimización | Ubicación | Beneficio |
| :--- | :--- | :--- |
| Errores de validación como `enum` | `utils/TrackForm.kt:7` | Validar no crea objetos |
| Validación sobre `CharSequence` | `utils/TrackForm.kt:24`, `:41` | Sin `toString()` por tecla |
| Expresiones regulares compiladas una sola vez | `utils/TrackForm.kt:19`, `:22`, `:36`, `:39` | No se recompilan en cada validación |
| `LiveData` se publica solo si el error cambió | `viewmodels/AssociateTrackViewModel.kt:36`, `:45` | Menos notificaciones a la UI |
| Protección contra doble toque | `viewmodels/AssociateTrackViewModel.kt:55` | Una sola petición |
| `POST /albums/{id}/tracks` sin reintentos | `network/NetworkServiceAdapter.kt:313-314` | No se duplica la canción |
| Listeners después de restaurar el estado | `ui/AssociateTrackFragment.kt:87` | No se valida de más al rotar |
| El detalle del álbum se recarga solo si se asoció una canción | `ui/AssociateTrackFragment.kt:133`; `ui/AlbumDetailFragment.kt:75-78` | Sin peticiones innecesarias al volver |

### HU09 – Listar coleccionistas · commit `ccdc5b4` (#151)

| Micro-optimización | Ubicación | Beneficio |
| :--- | :--- | :--- |
| Parseo del JSON fuera del hilo principal (`withContext(dispatcher)`) | `network/NetworkServiceAdapter.kt:284` | Evita riesgo de ANR al recibir la lista |
| Bucle por índice al parsear | `network/NetworkServiceAdapter.kt:103` (`parseCollectors`) | Sin iteradores |
| Lista de tarjetas con capacidad inicial y bucle por índice | `ui/CollectorFragment.kt:64-65` | Sin redimensionamientos ni iteradores |
| Reutiliza `CatalogListWidget` (`ListAdapter` + `DiffUtil`, del sprint anterior) | `ui/CollectorFragment.kt:69` | Solo se redibujan las tarjetas que cambian |
| Corrutina en `viewModelScope`, que propaga la cancelación | `viewmodels/CollectorViewModel.kt:37-42` | La petición se cancela con el ViewModel |
| Binding liberado en `onDestroyView` | `ui/CollectorFragment.kt:85-87` | Evita fugas de la vista |

### Limpieza guiada por Lint · commit `034e87a` (#155)

| Micro-optimización | Ubicación | Beneficio |
| :--- | :--- | :--- |
| Se eliminó código muerto: `adapters/BindingAdapters.kt` completo, `setLabel()` y `setHint()` de `DropdownListWidget`, la propiedad `items` de `CatalogListWidget` y un `onViewRecycled` vacío en `RelatedAlbumsAdapter` | Ver diff del commit `034e87a` | Menos clases y métodos en el APK y menos código que mantener |
| Se eliminaron recursos sin uso: `layout/comment_item.xml`, `menu/menu_main.xml`, los `dimens.xml` de `values`, `values-land`, `values-w600dp` y `values-w1240dp`, el color `stroke_color` y dos estilos | Ver diff del commit `034e87a` | Empaquetado más liviano y menos recursos para cargar |
| `sinalbum.jpeg` se movió a `drawable-nodpi` | `res/drawable-nodpi/sinalbum.jpeg` | Android no la reescala según la densidad de la pantalla, así que no se decodifica una versión ampliada en memoria |
| Los bucles por índice quedaron documentados con `@Suppress("ReplaceManualRangeWithIndicesCalls")` | `ui/AlbumFragment.kt:39`, `ui/AlbumDetailFragment.kt:41`, `ui/PerformerFragment.kt:39`, `ui/AssociateAlbumFragment.kt:37`, `ui/CollectorFragment.kt:31`, `ui/widgets/DropdownListWidget.kt:63`, `:82`, `viewmodels/AssociateAlbumViewModel.kt:47` | Se conserva la optimización de memoria del sprint anterior (#130) sin que el analizador sugiera revertirla |

---

## Estado al cierre del sprint

- **0 errores de Lint** en todos los commits del sprint.
- **HU05, HU06 y HU09 no agregaron advertencias.**
- **Tras la limpieza de #155 el proyecto llegó a 0 advertencias.** Hoy `develop` (`851087d`) tiene 5, todas corregibles:
  - 4 `UnusedResources`, reintroducidos en #156: los textos `action_settings` (`res/values/strings.xml:3`), `txt_no_comments` (`:5`), `associate_album_subtitle` (`:45`) y `associate_album_success` (`:49`). Se resuelven eliminándolos.
  - 1 `LabelFor`, agregado en #172: `res/layout/dropdown_list_widget.xml:10` usa `android:labelFor` sin `android:text` ni `android:contentDescription` en la misma vista. Se resuelve agregando uno de esos dos atributos.

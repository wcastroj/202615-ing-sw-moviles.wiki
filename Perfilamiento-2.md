<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Perfilamiento de la app</h1>
<h2>Objetivo</h2>
<p>Conocer el consumo de recursos (CPU, memoria e hilos) de la aplicación en todas sus historias de usuario (HU01 a HU09), identificar oportunidades de mejora y comparar el comportamiento de la versión final en dispositivos de distinta gama.</p>
<h2>Entorno</h2>

Dispositivo | Android | RAM | Versión perfilada
-- | -- | -- | --
Motorola moto g54 5G | 15 (API 35) | 8 GB | Final
Samsung Galaxy A24 | 16 (API 36) | 4 GB | Final
Motorola moto g15 | 15 (API 35) | 4 GB | Final


<h2>Hallazgos</h2>
<ol>
<li><strong>Las imágenes concentran el mayor consumo de memoria.</strong> En los tres dispositivos, las mayores subidas ocurren al cargar el catálogo de álbumes, el detalle de un álbum y los listados de artistas y coleccionistas, principalmente en memoria nativa y gráfica.</li>
<li><strong>El uso de CPU es bajo.</strong> En los tres dispositivos la app se mantiene en ≈3 % o menos durante todo el recorrido; los picos mayores de la gráfica corresponden a otros procesos del sistema.</li>
<li><strong>Los formularios nuevos son livianos.</strong> Crear álbum (HU05), Asociar canción (HU06) y Asociar álbum (HU08) cambian la memoria en 2 MB o menos al guardar. Al abrirlos se libera memoria gráfica, porque dejan de dibujarse las imágenes de la pantalla anterior (hasta −40 MB en el moto g15 al abrir Asociar álbum).</li>
<li><strong>En los dispositivos de 4 GB actúa más el recolector de basura.</strong> En el Galaxy A24 y el moto g15 el recolector pasó ≈9 veces durante el recorrido, frente a 1 vez en el moto g54. En el Galaxy A24 Glide volvió a decodificar imágenes al regresar a las pantallas (47 <code>Bitmap</code> creados y 38 liberados, frente a 26 en el moto g54).</li>
<li><strong>Después de cada escritura se vuelve a pedir la información completa al backend.</strong> Al publicar un comentario se recarga el detalle del álbum (<code>Comment</code> = 3 con 1 comentario inicial, en el moto g54 y el Galaxy A24); en el Galaxy A24 también se recarga después de asociar una canción (<code>AlbumDetail</code> = 4). Al asociar un álbum se vuelve a pedir el detalle del artista (<code>getPerformerDetail</code> = 4), y el catálogo se pide de nuevo cada vez que se regresa a él (<code>getAlbums</code> = 4 a 6).</li>
<li><strong>Las escrituras usan una sola vía.</strong> Las cuatro escrituras del recorrido (comentario, crear álbum, asociar canción y asociar álbum) pasan por el mismo método <code>postJson</code> del adaptador de red (4 <code>JsonObjectRequest</code> en los tres dispositivos) y se ejecutan con corrutinas.</li>
<li><strong>No hay pantallas duplicadas.</strong> Fragments y ViewModels se crean una sola vez por pantalla; el listado de coleccionistas (HU09) crea un solo Fragment, ViewModel y Repository.</li>
</ol>
<h2>Oportunidades de mejora</h2>
<ul>
<li>Cargar las imágenes con Glide al tamaño en que se muestran (<code>override</code> o <code>thumbnail</code>), para reducir la memoria nativa y gráfica y evitar volver a decodificarlas en los dispositivos de 4 GB.</li>
<li>Después de publicar un comentario o asociar una canción, agregarlos a los datos que ya están en memoria en lugar de volver a pedir el detalle completo del álbum.</li>
<li>Conservar el catálogo de álbumes en el ViewModel o el repositorio, para no pedirlo de nuevo al backend cada vez que se regresa a él.</li>
</ul>
<h2>Observaciones</h2>
<ul>
<li>LeakCanary se desactivó durante las mediciones, porque no funciona en modo <em>profileable</em>.</li>
<li>Se realizó una sola ejecución por tarea y dispositivo; los resultados pueden variar entre ejecuciones.</li>
<li>El backend en Render se apaga tras 15 minutos sin uso y reinicia sus datos periódicamente. Antes de cada grabación se verificó que estuviera activo y cuántos comentarios tenía el álbum evaluado: 1 en el moto g54 y el Galaxy A24, y 2 en el moto g15.</li>
<li>En el moto g15 los conteos de las clases de la app y de <code>JSONObject</code> son menores que en los otros dispositivos, mientras que los de imágenes y peticiones de red coinciden; por eso sus conteos de modelos (<code>Comment</code>, <code>AlbumDetail</code>) no se usan para concluir si hubo recarga. Lo mismo ocurrió en la entrega anterior.</li>
<li>La grabación de <em>Allocations</em> del moto g15 se repitió porque en el primer intento entraron llamadas y se abrió un álbum fuera del recorrido.</li>
</ul>
<h2>Reportes detallados</h2>
<p>Cada reporte incluye el consumo de recursos por historia de usuario, el análisis de objetos creados y las capturas del Profiler.</p>
<ul>
<li><a href="https://github.com/user-attachments/files/35556694/Perfilamiento.moto.g54.Entrega.3.pdf">moto g54 · versión final</a></li>
<li><a href="https://github.com/user-attachments/files/35556697/Perfilamiento.Samsung.Galaxy.A24.Entrega.3.pdf">Samsung Galaxy A24 · versión final</a></li>
<li><a href="https://github.com/user-attachments/files/35556687/Perfilamiento.moto.g15.Entrega.3.pdf">moto g15 · versión final</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Perfilamiento de la app

## Objetivo

Conocer el consumo de recursos (CPU, memoria e hilos) de la aplicación en todas sus historias de usuario (HU01 a HU09), identificar oportunidades de mejora y comparar el comportamiento de la versión final en dispositivos de distinta gama.

## Entorno

| Dispositivo | Android | RAM | Versión perfilada |
|---|---|---|---|
| Motorola moto g54 5G | 15 (API 35) | 8 GB | Final |
| Samsung Galaxy A24 | 16 (API 36) | 4 GB | Final |
| Motorola moto g15 | 15 (API 35) | 4 GB | Final |

- **Herramienta:** Android Studio Profiler.
- **Tareas:** *View Live Telemetry* (CPU, memoria e hilos), en modo *profileable*, y *Java/Kotlin Allocations* (objetos creados), en modo *debuggable*, que es el único modo que admite esta tarea.
- **Backend:** desplegado en Render (`https://backvynils-q6yc.onrender.com/`).

## Metodología

En todas las mediciones se ejecutó el mismo recorrido, con pausas de unos 10 segundos entre acciones para separar la actividad de cada paso en las gráficas:

1. Inicio en la pantalla de Login.
2. Ingreso como coleccionista y consulta del catálogo de álbumes, con desplazamiento hasta el final y de regreso (HU01).
3. Consulta del detalle de un álbum, con desplazamiento dentro del detalle (HU02).
4. Publicación de un comentario en el álbum y regreso al catálogo (HU07).
5. Creación de un álbum con el formulario (listas desplegables y calendario) y búsqueda del álbum creado en el catálogo (HU05).
6. Consulta del detalle del álbum creado (HU02) y asociación de una canción (HU06).
7. Consulta del listado de artistas (HU03).
8. Consulta del detalle de un artista, con desplazamiento (HU04).
9. Asociación de un álbum al artista y regreso (HU08).
10. Consulta del listado de coleccionistas (HU09).

La memoria se leyó con el cursor del Profiler (valores exactos). La CPU y los hilos se leyeron de los ejes de las gráficas, por lo que son aproximados.

## Resumen de resultados

| Métrica | moto g54 | Galaxy A24 | moto g15 |
|---|---|---|---|
| Memoria al inicio (Login) | 84,7 MB | 81,4 MB | 62,4 MB |
| Memoria máxima del recorrido | 202,2 MB | 166,3 MB | 159,3 MB |
| Memoria al final del recorrido | 197,5 MB | 166,3 MB | 133,2 MB |
| Pico de CPU de la app | ≈3 % | ≈3 % | ≈3 % |
| Hilos al inicio → al final | ≈20 → 41 | ≈31 → 50 | ≈24 → 40 |
| Pasadas del recolector de basura (*Allocations*) | 1 | ≈9 | ≈9 |
| Objetos de la app creados (`vinyls`) | 674 | 713 | 345 |
| `JSONObject` creados | 110 | 116 | 58 |
| `Bitmap` creados / liberados | 26 / 6 | 47 / 38 | 28 / 5 |

## Memoria por historia de usuario

Memoria total al terminar el paso principal de cada historia de usuario:

| Historia de usuario | moto g54 | Galaxy A24 | moto g15 |
|---|---|---|---|
| HU01 · Catálogo de álbumes | 130,1 MB | 109,0 MB | 110,6 MB |
| HU02 · Detalle de álbum | 146,0 MB | 127,6 MB | 126,0 MB |
| HU07 · Comentar un álbum | 129,8 MB | 96,4 MB | 108,0 MB |
| HU05 · Crear álbum | 140,2 MB | 116,9 MB | 94,6 MB |
| HU06 · Asociar canción a un álbum | 176,2 MB | 127,1 MB | 123,7 MB |
| HU03 · Listado de artistas | 199,2 MB | 161,9 MB | 155,4 MB |
| HU04 · Detalle de artista | 202,2 MB | 162,7 MB | 159,1 MB |
| HU08 · Asociar álbum a un artista | 162,6 MB | 156,1 MB | 120,8 MB |
| HU09 · Listado de coleccionistas | 197,5 MB | 166,3 MB | 133,2 MB |

## Hallazgos

1. **Las imágenes concentran el mayor consumo de memoria.** En los tres dispositivos, las mayores subidas ocurren al cargar el catálogo de álbumes, el detalle de un álbum y los listados de artistas y coleccionistas, principalmente en memoria nativa y gráfica.
2. **El uso de CPU es bajo.** En los tres dispositivos la app se mantiene en ≈3 % o menos durante todo el recorrido; los picos mayores de la gráfica corresponden a otros procesos del sistema.
3. **Los formularios nuevos son livianos.** Crear álbum (HU05), Asociar canción (HU06) y Asociar álbum (HU08) cambian la memoria en 2 MB o menos al guardar. Al abrirlos se libera memoria gráfica, porque dejan de dibujarse las imágenes de la pantalla anterior (hasta −40 MB en el moto g15 al abrir Asociar álbum).
4. **En los dispositivos de 4 GB actúa más el recolector de basura.** En el Galaxy A24 y el moto g15 el recolector pasó ≈9 veces durante el recorrido, frente a 1 vez en el moto g54. En el Galaxy A24 Glide volvió a decodificar imágenes al regresar a las pantallas (47 `Bitmap` creados y 38 liberados, frente a 26 en el moto g54).
5. **Después de cada escritura se vuelve a pedir la información completa al backend.** Al publicar un comentario se recarga el detalle del álbum (`Comment` = 3 con 1 comentario inicial, en el moto g54 y el Galaxy A24); en el Galaxy A24 también se recarga después de asociar una canción (`AlbumDetail` = 4). Al asociar un álbum se vuelve a pedir el detalle del artista (`getPerformerDetail` = 4), y el catálogo se pide de nuevo cada vez que se regresa a él (`getAlbums` = 4 a 6).
6. **Las escrituras usan una sola vía.** Las cuatro escrituras del recorrido (comentario, crear álbum, asociar canción y asociar álbum) pasan por el mismo método `postJson` del adaptador de red (4 `JsonObjectRequest` en los tres dispositivos) y se ejecutan con corrutinas.
7. **No hay pantallas duplicadas.** Fragments y ViewModels se crean una sola vez por pantalla; el listado de coleccionistas (HU09) crea un solo Fragment, ViewModel y Repository.

## Oportunidades de mejora

- Cargar las imágenes con Glide al tamaño en que se muestran (`override` o `thumbnail`), para reducir la memoria nativa y gráfica y evitar volver a decodificarlas en los dispositivos de 4 GB.
- Después de publicar un comentario o asociar una canción, agregarlos a los datos que ya están en memoria en lugar de volver a pedir el detalle completo del álbum.
- Conservar el catálogo de álbumes en el ViewModel o el repositorio, para no pedirlo de nuevo al backend cada vez que se regresa a él.

## Observaciones

- LeakCanary se desactivó durante las mediciones, porque no funciona en modo *profileable*.
- Se realizó una sola ejecución por tarea y dispositivo; los resultados pueden variar entre ejecuciones.
- El backend en Render se apaga tras 15 minutos sin uso y reinicia sus datos periódicamente. Antes de cada grabación se verificó que estuviera activo y cuántos comentarios tenía el álbum evaluado: 1 en el moto g54 y el Galaxy A24, y 2 en el moto g15.
- En el moto g15 los conteos de las clases de la app y de `JSONObject` son menores que en los otros dispositivos, mientras que los de imágenes y peticiones de red coinciden; por eso sus conteos de modelos (`Comment`, `AlbumDetail`) no se usan para concluir si hubo recarga. Lo mismo ocurrió en la entrega anterior.
- La grabación de *Allocations* del moto g15 se repitió porque en el primer intento entraron llamadas y se abrió un álbum fuera del recorrido.

## Reportes detallados

Cada reporte incluye el consumo de recursos por historia de usuario, el análisis de objetos creados y las capturas del Profiler.

- [[moto g54 · versión final](https://github.com/user-attachments/files/35556694/Perfilamiento.moto.g54.Entrega.3.pdf)](https://github.com/user-attachments/files/35556694/Perfilamiento.moto.g54.Entrega.3.pdf)
- [[Samsung Galaxy A24 · versión final](https://github.com/user-attachments/files/35556697/Perfilamiento.Samsung.Galaxy.A24.Entrega.3.pdf)](https://github.com/user-attachments/files/35556697/Perfilamiento.Samsung.Galaxy.A24.Entrega.3.pdf)
- [[moto g15 · versión final](https://github.com/user-attachments/files/35556687/Perfilamiento.moto.g15.Entrega.3.pdf)](https://github.com/user-attachments/files/35556687/Perfilamiento.moto.g15.Entrega.3.pdf)
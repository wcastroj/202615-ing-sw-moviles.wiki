<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Perfilamiento de la app</h1>
<h2>Objetivo</h2>
<p>Conocer el consumo de recursos (CPU, memoria e hilos) de la aplicación en las historias de usuario HU01, HU02, HU03, HU04 y HU07, identificar oportunidades de mejora y comparar el comportamiento de la aplicación antes y después de aplicar las optimizaciones.</p>
<h2>Entorno</h2>

Dispositivo | Android | RAM | Versión perfilada
-- | -- | -- | --
Motorola moto g54 5G | 15 (API 35) | 8 GB | Inicial (línea base) y optimizada
Samsung Galaxy A24 | 16 (API 36) | 4 GB | Optimizada
Motorola moto g15 | 15 (API 35) | 4 GB | Optimizada


<p>La versión optimizada reduce el uso de CPU en los pasos de mayor trabajo, carga la información de forma asíncrona mediante corrutinas y libera la memoria de las imágenes que salen de pantalla. La memoria total al final del recorrido se mantiene en un nivel similar.</p>
<h2>Hallazgos</h2>
<ol>
<li><strong>Las imágenes concentran el mayor consumo de memoria.</strong> En los tres dispositivos, las mayores subidas de memoria ocurren al cargar el catálogo de álbumes y el listado de artistas, principalmente en memoria nativa y gráfica.</li>
<li><strong>El uso de CPU es bajo.</strong> En el moto g54 y el Galaxy A24 el pico de la app es de ≈3–4 %. En el moto g15 llega a ≈15 % por su procesador de gama más baja.</li>
<li><strong>En los dispositivos de 4 GB actúa el recolector de basura.</strong> En el Galaxy A24 se liberaron objetos durante el recorrido y algunas imágenes se volvieron a decodificar al reaparecer en pantalla (34 <code>Bitmap</code> para ≈27 imágenes distintas).</li>
<li><strong>Al publicar un comentario se vuelve a pedir el detalle completo del álbum.</strong> En el moto g54 y el Galaxy A24, las canciones y los comentarios se cargaron dos veces (2 <code>AlbumDetail</code>, 20 <code>Track</code>). En el moto g15 la recarga no se ejecutó, por lo que el comportamiento no es consistente entre ejecuciones.</li>
<li><strong>No hay pantallas duplicadas.</strong> Fragments y ViewModels se crean una sola vez por pantalla, y la caché de Glide evita decodificar dos veces la misma imagen.</li>
</ol>
<h2>Oportunidades de mejora</h2>
<ul>
<li>Cargar las imágenes con Glide al tamaño en que se muestran (<code>override</code> o <code>thumbnail</code>), para reducir la memoria nativa y gráfica.</li>
<li>Después de publicar un comentario, agregarlo a la lista que ya está en memoria en lugar de volver a pedir el detalle completo.</li>
<li>Conservar en el ViewModel los ítems ya construidos de las listas, para no reconstruirlos al regresar a ellas.</li>
</ul>
<h2>Observaciones</h2>
<ul>
<li>LeakCanary se desactivó durante las mediciones, porque no funciona en modo <em>profileable</em>.</li>
<li>Se realizó una sola ejecución por tarea y dispositivo; los resultados pueden variar entre ejecuciones.</li>
<li>En la grabación de <em>Allocations</em> del Galaxy A24 no quedaron registrados los objetos de la lista de álbumes (<code>Album</code> = 3 y <code>JSONObject</code> = 105); los demás conteos coinciden con los otros dispositivos.</li>
<li>El número de comentarios del álbum cambió entre mediciones, porque cada recorrido publica uno nuevo.</li>
</ul>
<h2>Reportes detallados</h2>
<p>Cada reporte incluye el consumo de recursos por historia de usuario, el análisis de objetos creados y las capturas del Profiler.</p>
<ul>
<li><a href="https://claude.ai/chat/enlace">moto g54 · versión inicial</a></li>
<li><a href="https://claude.ai/chat/enlace">moto g54 · versión optimizada</a></li>
<li><a href="https://claude.ai/chat/enlace">Samsung Galaxy A24 · versión optimizada</a></li>
<li><a href="https://claude.ai/chat/enlace">moto g15 · versión optimizada</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Perfilamiento de la app

## Objetivo

Conocer el consumo de recursos (CPU, memoria e hilos) de la aplicación en las historias de usuario HU01, HU02, HU03, HU04 y HU07, identificar oportunidades de mejora y comparar el comportamiento de la aplicación antes y después de aplicar las optimizaciones.

## Entorno

| Dispositivo | Android | RAM | Versión perfilada |
|---|---|---|---|
| Motorola moto g54 5G | 15 (API 35) | 8 GB | Inicial (línea base) y optimizada |
| Samsung Galaxy A24 | 16 (API 36) | 4 GB | Optimizada |
| Motorola moto g15 | 15 (API 35) | 4 GB | Optimizada |

- **Herramienta:** Android Studio Profiler.
- **Tareas:** *View Live Telemetry* (CPU, memoria e hilos), en modo *profileable*, y *Java/Kotlin Allocations* (objetos creados), en modo *debuggable*, que es el único modo que admite esta tarea.
- **Backend:** local, con los mismos datos en todas las mediciones.

## Metodología

En todas las mediciones se ejecutó el mismo recorrido, con pausas entre acciones para separar la actividad de cada paso en las gráficas:

1. Ingreso como coleccionista y consulta del catálogo de álbumes, con desplazamiento hasta el final y de regreso (HU01).
2. Consulta del detalle de un álbum, con desplazamiento dentro del detalle (HU02).
3. Publicación de un comentario en el álbum (HU07).
4. Regreso al catálogo, consulta del listado de artistas y desplazamiento por la lista (HU03).
5. Consulta del detalle de un artista y regreso al listado (HU04).

La memoria se leyó con el cursor del Profiler (valores exactos). La CPU y los hilos se leyeron de los ejes de las gráficas, por lo que son aproximados.

## Resumen de resultados

| Métrica | moto g54 (inicial) | moto g54 (optimizada) | Galaxy A24 (optimizada) | moto g15 (optimizada) |
|---|---|---|---|---|
| Memoria al inicio (Login) | 84,7 MB | 86,5 MB | 75,6 MB | 49,6 MB |
| Memoria al final del recorrido | 212,1 MB | 219,8 MB | 187,6 MB | 199,3 MB |
| Pico de CPU de la app | ≈13 % | ≈4 % | ≈3 % | ≈15 % |
| Hilos al inicio → al final | ≈16 → 31 | ≈28 → 39 | ≈26 → 40 | ≈36 → 50 |
| Objetos de la app creados (`vinyls`) | 598 | 551 | 464 | 345 |
| `JSONObject` creados | 143 | 137 | 105 | 113 |
| `Bitmap` creados | 30 | 29 | 34 | 25 |

## Comparación antes y después de las optimizaciones (moto g54)

| Aspecto | Versión inicial | Versión optimizada |
|---|---|---|
| Pico de CPU al cargar el catálogo | ≈8 % | ≈3 % |
| Pico de CPU al desplazar el catálogo | ≈13 % | ≈4 % |
| Memoria liberada al volver arriba en el catálogo | −0,5 MB | −10,8 MB |
| Memoria liberada al volver arriba en la lista de artistas | −2,4 MB | −10,9 MB |
| Carga de las listas | En un solo tramo | En dos tramos (datos y luego imágenes), con corrutinas |
| Memoria al final del recorrido | 212,1 MB | 219,8 MB |

La versión optimizada reduce el uso de CPU en los pasos de mayor trabajo, carga la información de forma asíncrona mediante corrutinas y libera la memoria de las imágenes que salen de pantalla. La memoria total al final del recorrido se mantiene en un nivel similar.

## Hallazgos

1. **Las imágenes concentran el mayor consumo de memoria.** En los tres dispositivos, las mayores subidas de memoria ocurren al cargar el catálogo de álbumes y el listado de artistas, principalmente en memoria nativa y gráfica.
2. **El uso de CPU es bajo.** En el moto g54 y el Galaxy A24 el pico de la app es de ≈3–4 %. En el moto g15 llega a ≈15 % por su procesador de gama más baja.
3. **En los dispositivos de 4 GB actúa el recolector de basura.** En el Galaxy A24 se liberaron objetos durante el recorrido y algunas imágenes se volvieron a decodificar al reaparecer en pantalla (34 `Bitmap` para ≈27 imágenes distintas).
4. **Al publicar un comentario se vuelve a pedir el detalle completo del álbum.** En el moto g54 y el Galaxy A24, las canciones y los comentarios se cargaron dos veces (2 `AlbumDetail`, 20 `Track`). En el moto g15 la recarga no se ejecutó, por lo que el comportamiento no es consistente entre ejecuciones.
5. **No hay pantallas duplicadas.** Fragments y ViewModels se crean una sola vez por pantalla, y la caché de Glide evita decodificar dos veces la misma imagen.

## Oportunidades de mejora

- Cargar las imágenes con Glide al tamaño en que se muestran (`override` o `thumbnail`), para reducir la memoria nativa y gráfica.
- Después de publicar un comentario, agregarlo a la lista que ya está en memoria en lugar de volver a pedir el detalle completo.
- Conservar en el ViewModel los ítems ya construidos de las listas, para no reconstruirlos al regresar a ellas.

## Observaciones

- LeakCanary se desactivó durante las mediciones, porque no funciona en modo *profileable*.
- Se realizó una sola ejecución por tarea y dispositivo; los resultados pueden variar entre ejecuciones.
- En la grabación de *Allocations* del Galaxy A24 no quedaron registrados los objetos de la lista de álbumes (`Album` = 3 y `JSONObject` = 105); los demás conteos coinciden con los otros dispositivos.
- El número de comentarios del álbum cambió entre mediciones, porque cada recorrido publica uno nuevo.

## Reportes detallados

Cada reporte incluye el consumo de recursos por historia de usuario, el análisis de objetos creados y las capturas del Profiler.

- [[moto g54 · versión inicial](https://claude.ai/chat/enlace)](enlace)
- [[moto g54 · versión optimizada](https://claude.ai/chat/enlace)](enlace)
- [[Samsung Galaxy A24 · versión optimizada](https://claude.ai/chat/enlace)](enlace)
- [[moto g15 · versión optimizada](https://claude.ai/chat/enlace)](enlace)
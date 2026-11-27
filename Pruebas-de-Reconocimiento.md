# Pruebas de Reconocimiento **Monkey**

## 1. Objetivo de la evaluación

Evaluar la estabilidad, tolerancia a fallos y robustez de la aplicación **Vinyls** (`com.example.vinyls_jetpack_application`) mediante pruebas aleatorias de estrés con **Android SDK Monkey** vía `adb` en el proyecto `202615-ing-sw-moviles`.

---

## 2. Entorno de pruebas y preparación del artefacto

* **Repositorio / rama:** `202615-ing-sw-moviles` (`develop`).
* **Paquete objetivo:** `com.example.vinyls_jetpack_application` (`MainActivity`).
* **Dispositivo físico de prueba:** **OPPO CPH2639** (Android 16 / `Baklava`), conectado por USB a la estación de trabajo macOS.
* **Compilación e instalación:** Se generó el APK de depuración con `sh gradlew assembleDebug` (`BUILD SUCCESSFUL in 5s`, 43 tareas accionables: 13 ejecutadas, 30 *up-to-date*) y se instaló mediante `adb install -r app/build/outputs/apk/debug/*.apk` (`Performing Streamed Install` -> `Success`).

### Evidencia de compilación e instalación

<img width="auto" height="auto" alt="Compilación_Instalación" src="https://github.com/user-attachments/assets/5d465e55-63c3-4a02-b8ea-26b9f798cf62" />

---

## 3. Escenarios ejecutados y resultados

Se ejecutaron dos escenarios con semillas reproducibles (`-s`) y distintos niveles de cadencia y distribución de eventos sobre el paquete restringido (`-p com.example.vinyls_jetpack_application`), redirigiendo los registros a archivos de texto en el Escritorio (`~/Desktop/oppo_monkey_500.txt` y `~/Desktop/oppo_monkey_2000.txt`):

| Escenario | Archivo de log | Semilla (`-s`) | Eventos objetivo | Eventos inyectados | Throttle (`--throttle`) | Distribución (`--pct-*`) | Tiempo transcurrido (`## Network stats`) | Eventos descartados (`:Dropped:`) | Crashes / ANR | Estado final |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :---: | :--- | :---: | :--- |
| **Escenario 1: Prueba estándar** | `~/Desktop/oppo_monkey_500.txt` | `202615` | 500 | **500** | 100 ms | Por defecto del SDK | 13.85 s (`13851ms`, `0ms mobile`, `0ms wifi`, `13851ms not connected`) | `keys=0, pointers=0, trackballs=0, flips=4, rotations=0` | 0 / 0 | **Aprobado (`// Monkey finished`)** |
| **Escenario 2: Estrés intensivo de UI** | `~/Desktop/oppo_monkey_2000.txt` | `180926` | 2.000 | **2.000** | 50 ms | 50% touch, 25% motion, 15% nav, 10% majornav | 39.69 s (`39692ms`, `0ms mobile`, `0ms wifi`, `39692ms not connected`) | `keys=0, pointers=0, trackballs=0, flips=0, rotations=0` | 0 / 0 | **Aprobado (`// Monkey finished`)** |

---

## 4. Comandos utilizados

```bash
# 1. Verificación del dispositivo conectado
adb devices

# 2. Compilación del APK debug e instalación vía ADB
sh gradlew assembleDebug && adb install -r app/build/outputs/apk/debug/*.apk

# 3. Escenario 1: Prueba estándar (500 eventos, throttle 100 ms, semilla 202615)
adb shell monkey -p com.example.vinyls_jetpack_application -s 202615 --throttle 100 -v -v 500 > ~/Desktop/oppo_monkey_500.txt 2>&1
tail -n 20 ~/Desktop/oppo_monkey_500.txt

# 4. Escenario 2: Estrés intensivo UI (2.000 eventos, throttle 50 ms, semilla 180926)
adb shell monkey -p com.example.vinyls_jetpack_application -s 180926 --throttle 50 --pct-touch 50 --pct-motion 25 --pct-nav 15 --pct-majornav 10 -v -v 2000 > ~/Desktop/oppo_monkey_2000.txt 2>&1
tail -n 20 ~/Desktop/oppo_monkey_2000.txt ```

---

## 5. Evidencias de ejecución y análisis técnico

### 5.1. Escenario 1 – 500 eventos inyectados

<img width="auto" height="auto" alt="Monkey_ 500_eventos" src="https://github.com/user-attachments/assets/2f447855-e621-4249-9167-26355c3146c0" />

* Se inyectaron la totalidad de los **500 eventos** con pausas de `100 ms` entre eventos, finalizando con `// Monkey finished`.
* El registro `:Dropped: keys=0 pointers=0 trackballs=0 flips=4 rotations=0` refleja `0` eventos descartados de teclado, puntero, *trackball* o rotación; los `4` eventos *flip* corresponden a cambios de estado de tapa/teclado abatible inexistentes en un teléfono tipo *bar* convencional y no afectan la validez de la prueba.

### 5.2. Escenario 2 – 2.000 eventos inyectados

<img width="2880" height="1800" alt="Monkey_2 000_eventos" src="https://github.com/user-attachments/assets/5bbb1627-9fa9-46c8-b656-f94cd067e042" />


* Se inyectaron los **2.000 eventos** con intervalo reducido de `50 ms` y pesos explícitos (`--pct-touch 50`, `--pct-motion 25`, `--pct-nav 15`, `--pct-majornav 10`), completando el recorrido en `39.69 s` sin caídas ni bloqueos (`// Monkey finished`).
* `:Dropped: keys=0 pointers=0 trackballs=0 flips=0 rotations=0` confirma que no hubo eventos descartados en ninguna categoría durante la ráfaga de estrés.
* La restricción `-p com.example.vinyls_jetpack_application` mantuvo el foco de prueba sobre la aplicación bajo evaluación sin interrupciones por apertura de aplicaciones externas.

---

## 6. Conclusiones

1. **Estabilidad confirmada en el dispositivo físico (`OPPO CPH2639`):** La aplicación **Vinyls** (`com.example.vinyls_jetpack_application`) superó tanto la prueba estándar (`500` eventos, `100 ms`) como la prueba de estrés intensivo (`2.000` eventos, `50 ms`) con **0 *crashes* y 0 *ANRs***, sumando **2.500 eventos aleatorios inyectados** de forma exitosa.
2. **Reproducibilidad y trazabilidad:** El uso de semillas fijas (`202615` y `180926`), el registro completo de las salidas en archivos de texto y las capturas de consola permiten auditar y repetir las pruebas de reconocimiento en futuras iteraciones del proyecto.

<br>
---
```
# Pruebas de Reconocimiento **Monkey**




# Pruebas de reconocimiento – Exploración sistemática (Firebase Robo)
--
 
## 1. Configuración de la ejecución
 
\| Parámetro \| Valor \|
\|---\|---\|
\| Herramienta \| Firebase Test Lab – Robo test \|
\| APK \| `Vivo_Sonika_Debug_v1.0.apk` (build debug) \|
\| Dispositivo \| Google Pixel 5 (`redfin`), Android 11 (API 30), `en_US`, vertical \|
\| Backend \| `https://backvynils-am1y.onrender.com/` \|
\| Fecha \| 26/11/2026 \|
\| Duración de la exploración \| ~5 minutos (298 s) \|
 
## 2. Resumen de resultados
 
\| Métrica \| Valor \|
\|---\|---\|
\| Acciones ejecutadas \| 101 (101 exitosas, 0 fallidas) \|
\| Pantallas (estados) distintas \| 23 \|
\| Actividades \| 1 (`MainActivity`, navegación por fragments) \|
\| Crashes (`FATAL EXCEPTION`) \| 0 \|
\| ANR (App Not Responding) \| 0 \|
\| Frames saltados (jank) reportados \| 0 \|
 
**Tipos de acción:** toques (`TAP`), texto (`TYPE_TEXT`), pulsación larga (`LONG_PRESS`), deslizamientos (`SWIPE`) y botón atrás del sistema (10).
 
**Elementos más usados por Robo:** barra de navegación inferior (Álbumes, Artistas, Coleccionistas), botón de regresar del encabezado, botón **Explorar** de las tarjetas, botón **Crear álbum**, menús desplegables de **Género** y **Disquera**, campo de fecha y botón **Asociar álbum**.
 
## 3. Grafo de exploración
 
<img width="auto" height="auto" alt="sitemap" src="https://github.com/user-attachments/assets/b8b0cc44-2e0a-4757-b4a6-60e53a33d0ee" />

 
## 4. Cobertura por funcionalidad
 
\| Funcionalidad \| ¿Alcanzada? \| Observaciones \|
\|---\|---\|---\|
\| Selección de rol (Visitante / Coleccionista) \| ✅ \| Entró con los dos roles. \|
\| Catálogo de álbumes \| ✅ \| Además hizo scroll en la lista. \|
\| Detalle de álbum \| ✅ \| "A Night at the Opera". \|
\| Catálogo de artistas \| ✅ \| Bandas y músicos en la misma vista. \|
\| Detalle de artista \| ✅ \| Rubén Blades, con sus álbumes relacionados. \|
\| Catálogo de coleccionistas \| ✅ \| \|
\| Crear álbum: formulario \| ✅ \| Llenó título y descripción, abrió los desplegables y el calendario. \|
\| Crear álbum: guardar \| ❌ \| No tocó **Guardar** (`btnSaveAlbum`). No logró completar todos los campos obligatorios. \|
\| Asociar álbum a artista: formulario \| ✅ \| Abrió la lista y probó enviar vacío; salió el mensaje de validación. \|
\| Asociar álbum: asociación exitosa \| ❌ \| No llegó a la pantalla de éxito. \|
\| Comentar álbum \| ❌ \| No tocó **Enviar comentario** (`btnSubmitComment`). \|
\| Asociar track a álbum \| ❌ \| No tocó **Asociar track** (`btnAssociateTrack`). \|
\| Pantalla de error de red \| ✅ \| Se mostró durante la exploración (ver H1). \|
 
**Cobertura funcional aproximada:** 9 de 13 flujos alcanzados. Los que faltan son flujos de escritura que necesitan datos válidos en varios campos. Robo escribe texto aleatorio, así que rara vez completa formularios con validaciones.
 
## 5. Hallazgos
 
\| # \| Tipo \| Descripción \| Evidencia \| Severidad \|
\|---\|---\|---\|---\|---\|
\| H1 \| Red / UX \| Al abrir **Artistas** apareció la pantalla de error de conexión ("¡Ups! Algo se desafinó en la señal") y un toast **"Network Error"** en inglés, mezclado con la interfaz en español. La causa probable es la lentitud del backend en Render al despertar (*cold start*). \|
<img width="auto" height="auto" alt="10" src="https://github.com/user-attachments/assets/1e1e42c2-6dc2-4d9f-a41b-c53e23096cd2" />
| Media \|
\| H2 \| UX \| Mientras se cargan los datos, el **Catálogo de Álbumes** y el **Catálogo de Coleccionistas** se ven vacíos: no hay indicador de carga ni mensaje. El usuario no sabe si está cargando o si no hay datos. \| 
<img width="auto" height="auto" alt="2" src="https://github.com/user-attachments/assets/edc0755c-41dc-4e56-8d14-5a2241827624" />
| Media \|
\| H3 \| UI (defecto) \| En **Asociar Álbum**, al enviar sin seleccionar, el mensaje "Por favor selecciona un álbum de la lista." **aparece duplicado**. `DropdownListWidget.showError()` pone el error en el `TextInputLayout` y además en un `TextView` aparte (`tvError`). Puede pasar lo mismo en los desplegables de Crear Álbum. \| 
<img width="auto" height="auto" alt="16" src="https://github.com/user-attachments/assets/73fe4901-fc84-4310-9237-2339f8db0b77" />
| Baja \|
\| H4 \| Navegación \| En **Detalle del Artista** abierto desde el detalle de un álbum, la barra inferior marca **Inicio** como pestaña activa, aunque el usuario no está en Inicio. \| 
<img width="auto" height="auto" alt="12" src="https://github.com/user-attachments/assets/c1ecf48b-6841-44e5-afab-3837ae811728" />
| Baja \|
\| H5 \| Contenido \| No cargan las imágenes de los artistas: Wikimedia responde HTTP 400 y `pm1.narvii.com` no responde (57 fallos de Glide). La app muestra un *placeholder* y no se cae. Es un problema de las URLs en los datos, no de la app. \| 
<img width="auto" height="auto" alt="11" src="https://github.com/user-attachments/assets/4ac08226-88bd-4e80-96ba-28534342423e" />
| Baja \|
\| H6 \| Texto \| Plural incorrecto en el detalle de artista: "**1 Premios**". \| 
<img width="auto" height="auto" alt="12" src="https://github.com/user-attachments/assets/f819f4ce-934f-4072-89df-a9c99444942c" />
| Baja \|
 
**Logcat:** no hay excepciones de la app. Los avisos repetidos (`couldn't find view with id ... textinput_helper_text`, 405 veces) vienen de la librería Material Components y no afectan el funcionamiento.
 
## 6. Capturas relevantes
 
\| Selección de rol \| Catálogo de álbumes \| Detalle de álbum \|
\|---\|---\|---\|
\| <img width="auto" height="auto" alt="1" src="https://github.com/user-attachments/assets/76cc2ac1-6145-4f43-9f59-30087fc0812b" />| 
<img width="auto" height="auto" alt="7" src="https://github.com/user-attachments/assets/0458fe23-e4db-4502-8ae9-a172ad0bd42f" />
| <img width="auto" height="auto" alt="8" src="https://github.com/user-attachments/assets/745117e7-2c08-4245-8719-41d2f43362db" />
|
 
\| Catálogo de artistas \| Detalle de artista \| Coleccionistas \|
\|---\|---\|---\|
\| 
<img width="auto" height="auto" alt="11" src="https://github.com/user-attachments/assets/435ad33c-98f8-4cc1-974d-ec599dbc5c46" />
ages/robo/robo-11.png) \| <img width="1080" height="2340" alt="12" src="https://github.com/user-attachments/assets/7f8b809e-451b-48f1-94b1-7a3fcbc2ef26" /> | <img width="1080" height="2340" alt="9" src="https://github.com/user-attachments/assets/5d6e6706-5a26-46f2-87d5-509f60afb6e1" />
 |
 
\| Crear álbum \| Calendario \| Asociar álbum (validación) \|
\|---\|---\|---\|
\| 
<img width="1080" height="2340" alt="20" src="https://github.com/user-attachments/assets/9e284dd5-0cdf-4fda-af1b-f736bfd4e07c" />
| <img width="1080" height="2340" alt="21" src="https://github.com/user-attachments/assets/7c58f222-b705-430b-bfe4-748d9364db84" />
| <img width="1080" height="2340" alt="16" src="https://github.com/user-attachments/assets/a8a3e930-6611-48f1-8209-2b2ea9cafc56" />
|
 
\| Catálogo vacío durante la carga (H2) \| Error de red (H1) \|
\|---\|---\|
\| 
<img width="1080" height="2340" alt="2" src="https://github.com/user-attachments/assets/4b574b2a-4eb0-49f6-80a5-57d2bce9cbc7" />
| <img width="1080" height="2340" alt="10" src="https://github.com/user-attachments/assets/40f2f5c0-fbd3-4dfd-a326-235d91004ce7" /> |
 

## 7. Conclusiones
 
- **Estabilidad:** en ~5 minutos de exploración y 101 acciones no hubo ningún crash ni ANR. La app es estable en Android 11.
- **Cobertura:** Robo recorrió todas las pantallas de consulta (álbumes, artistas, coleccionistas y sus detalles) y abrió los formularios de creación y asociación. No completó los flujos de escritura (crear álbum, comentar, asociar track, asociar álbum con éxito) porque las validaciones exigen datos válidos. Esos flujos ya los cubren las pruebas E2E con Espresso.
- **Manejo de errores:** cuando el backend falló, la app mostró su pantalla de error en lugar de cerrarse (H1).
 
**Acciones propuestas:**
1. Agregar un indicador de carga en los catálogos (H2).
2. Traducir el mensaje "Network Error" del toast (H1).
3. Quitar el mensaje de error duplicado en `DropdownListWidget` (H3).
4. Corregir la pestaña activa de la barra inferior en el detalle de artista (H4).
5. Manejar el plural de "Premios" (H6).
6. Para cubrir los formularios, configurar un **Robo script** o *test inputs* en Test Lab con valores válidos.


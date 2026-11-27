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
tail -n 20 ~/Desktop/oppo_monkey_2000.txt
```

---

## 5. Evidencias de ejecución y análisis técnico

### 5.1. Escenario 1 – 500 eventos inyectados

<img width="auto" height="auto" alt="Monkey_ 500_eventos" src="https://github.com/user-attachments/assets/2f447855-e621-4249-9167-26355c3146c0" />

* Se inyectaron la totalidad de los **500 eventos** con pausas de `100 ms` entre eventos, finalizando con `// Monkey finished`.
* El registro `:Dropped: keys=0 pointers=0 trackballs=0 flips=4 rotations=0` refleja `0` eventos descartados de teclado, puntero, *trackball* o rotación; los `4` eventos *flip* corresponden a cambios de estado de tapa/teclado abatible inexistentes en un teléfono tipo *bar* convencional y no afectan la validez de la prueba.

### 5.2. Escenario 2 – 2.000 eventos inyectados

<img width="auto" height="auto" alt="Monkey_2 000_eventos" src="https://github.com/user-attachments/assets/5bbb1627-9fa9-46c8-b656-f94cd067e042" />


* Se inyectaron los **2.000 eventos** con intervalo reducido de `50 ms` y pesos explícitos (`--pct-touch 50`, `--pct-motion 25`, `--pct-nav 15`, `--pct-majornav 10`), completando el recorrido en `39.69 s` sin caídas ni bloqueos (`// Monkey finished`).
* `:Dropped: keys=0 pointers=0 trackballs=0 flips=0 rotations=0` confirma que no hubo eventos descartados en ninguna categoría durante la ráfaga de estrés.
* La restricción `-p com.example.vinyls_jetpack_application` mantuvo el foco de prueba sobre la aplicación bajo evaluación sin interrupciones por apertura de aplicaciones externas.

---

## 6. Conclusiones

1. **Estabilidad confirmada en el dispositivo físico (`OPPO CPH2639`):** La aplicación **Vinyls** (`com.example.vinyls_jetpack_application`) superó tanto la prueba estándar (`500` eventos, `100 ms`) como la prueba de estrés intensivo (`2.000` eventos, `50 ms`) con **0 *crashes* y 0 *ANRs***, sumando **2.500 eventos aleatorios inyectados** de forma exitosa.
2. **Reproducibilidad y trazabilidad:** El uso de semillas fijas (`202615` y `180926`), el registro completo de las salidas en archivos de texto y las capturas de consola permiten auditar y repetir las pruebas de reconocimiento en futuras iteraciones del proyecto.


---

</br>

# Pruebas de Reconocimiento **Monkey**
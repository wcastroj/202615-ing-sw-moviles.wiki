# Automatización de Compilación y Distribución de APK

---

## Justificación de la implementación

En el desarrollo de aplicaciones móviles modernas, la compilación y distribución manual de instaladores (`.apk`) representa un cuello de botella crítico y una fuente común de errores humanos:
* Depende de que cada desarrollador tenga el entorno local idéntico (versión exacta de Java, SDKs de Android, memoria).
* Dificulta el trabajo del tutor al compartir instaladores mediante el release del repositorio.
* Carece de trazabilidad respecto a qué commit o cambio exacto corresponde cada binario generado.

Y es por lo anterior que, se implementó un Action automatizado que se encarga de:
1. Compilar en un contenedor limpio de Ubuntu con **JDK 21** la aplicación.
2. Generar de forma automática en cada `push` a la rama `release` y también de forma manual desde el Action.
5. Versionar las diferentes APKs y alojarlas directamente en GitHub con una política de retención de 7 días.

---

## Decisiones técnicas

### Alineación de Java a JDK 21
El proyecto tiene configurado en su `build.gradle`:
```groovy
compileOptions {
    sourceCompatibility JavaVersion.VERSION_21
    targetCompatibility JavaVersion.VERSION_21
}
kotlinOptions {
    jvmTarget = '21'
}
```
Para evitar fallas de incompatibilidad de bytecode entre el compilador de Kotlin/Java y el entorno de integración continua, el pipeline se configuró explícitamente con **Java 21**, usando la distribución empresarial **Temurin** y la caché nativa de Gradle para acelerar los tiempos de compilación.

### Inyección de Configuración mediante BuildConfig
Se desacopló la URL del servidor backend del código fuente fijo. Mediante la directiva:
```groovy
def backendUrl = project.findProperty("BACKEND_URL") ?: "https://backvynils-q6yc.onrender.com/"
buildConfigField "String", "BACKEND_URL", "\"${backendUrl}\""
```

El pipeline puede sobreescribir la URL en tiempo de compilación con la variable de repositorio `vars.BACKEND_URL` vía `-PBACKEND_URL`, manteniendo un fallback seguro si no se suministra ninguna.

### Personalización de Salida en Gradle
Se configuró el hook de variantes de aplicación en `app/build.gradle`:
```groovy
applicationVariants.all { variant ->
    variant.outputs.all {
        outputFileName = "Vivo Sonika ${variant.name.capitalize()} v${variant.versionName}.apk"
    }
}
```

---

## Cómo Descargar e Instalar el APK

A continuación se detalla la guía visual para que obtengan la última versión ejecutable de la aplicación.

---

### Paso 1: Ingresar a la pestaña "Actions" del repositorio
1. En la barra superior de navegación del repositorio, clic en la pestaña **Actions**.

> [!NOTE]
> Aquí podrás visualizar el historial de todas las ejecuciones de los flujos de integración continua.

<img width="auto" height="auto" alt="imagen" src="https://github.com/user-attachments/assets/480dc1b9-c84a-4df1-9ef0-48aa444052fe" />

---

### Paso 2: Seleccionar el flujo "Build APK"
1. En el menú lateral izquierdo (bajo la sección **Actions** / **All workflows**), localizar y hacer clic en el flujo **Build APK**.

<img width="auto" height="auto" alt="imagen" src="https://github.com/user-attachments/assets/44c140a5-f506-4d6a-b230-00846a375880" />
---

### Paso 3: Acceder a la última ejecución exitosa
1. En el listado central de ejecuciones, hacer clic sobre la más reciente que tenga un círculo verde de verificación (**✅**).

<img width="auto" height="auto" alt="imagen" src="https://github.com/user-attachments/assets/d5213f6b-7227-46b5-91a9-d2a7036c575f" />

---

### Paso 4: Descargar el Artefacto (Artifact)
1. Al ingresar al detalle de la ejecución, bajar hasta el final de la página a la sección **Artifacts**.
2. Se observará el paquete disponible con el nombre del artefacto.
3. Clic sobre el nombre del artefacto para iniciar la descarga. Se descargará un archivo comprimido `.zip`.

<img width="auto" height="auto" alt="imagen" src="https://github.com/user-attachments/assets/8590db6b-731d-4e0c-9eda-8d5a9cfdae34" />

---

### Paso 5: Descomprimir y Extraer el APK
1. Abrir la carpeta de descargas.
2. Descomprimir el archivo `.zip`.
3. Se observará el instalador con su nombre estandarizado.

<img width="auto" height="auto" alt="imagen" src="https://github.com/user-attachments/assets/f660c4f9-5fa1-4006-8a84-8dab9a122274" />

<img width="auto" height="auto" alt="imagen" src="https://github.com/user-attachments/assets/1b330a20-d355-4cff-b390-13bbffcd72cd" />

---

### Paso 6: Instalación en Dispositivo Android
1. Transferir o descargar el archivo `.apk` a un teléfono Android o emulador.
2. Pulsar sobre el archivo para ejecutar el instalador.
3. Si el sistema operativo lo solicita, autorizar la opción **"Instalar aplicaciones de fuentes desconocidas"** para este archivo.
4. Presionar **Instalar** y luego **Abrir** para ver la aplicación conectada al backend configurado.

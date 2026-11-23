# Estrategia de pruebas

## Inventario

En el siguiente link podrá descargar el inventario de la estrategia de pruebas del sprint 1:

[Estrategia de Pruebas para Sprint 1 (HU01-HU02).pdf](https://github.com/user-attachments/files/34255473/Estrategia.de.Pruebas.para.Sprint.1.HU01-HU02.pdf)


## Scripts / Casos de prueba en Espresso implementados

[Script Album Unitarias](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/network/AlbumParserTest.kt)

[Script Album Detail Unitarias](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/network/AlbumDetailParserTest.kt)

[Script Album Integracion](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/repositories/AlbumRepositoryTest.kt)

[Script Album Integracion Integracion](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/repositories/AlbumDetailRepositoryTest.kt)

[Script Album Detail](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/repositories/AlbumDetailRepositoryTest.kt)  

[Script Album Detail E2E](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/androidTest/java/com/example/vinyls_application/e2e/AlbumDetailE2ETest.kt)

[Script Album E2E](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/androidTest/java/com/example/vinyls_application/e2e/AlbumListTest.kt)


## Reportes de defectos

Aquí deben ir los links de los posibles issues que encontremos.
1. issue -> en dark se ocultan algunos textos.

## Resultados de ejecución de pruebas

Aquí toca subir un screenshot con el resultado del action de pruebas unitarias y de integración.
Resultados de pruebas E2E en Android 13 con Api33:  [Resultados](https://uniandes-my.sharepoint.com/:f:/g/personal/w_castroj_uniandes_edu_co/IgC_SI9YjGwHQqzj0bEozA4BAXACsDjRCXtIegufQVz5I24?e=3q299K)
Resultados de pruebas E2E en Android 13 con api33
Aquí toca subir video de manuales

Resultado de pruebas manuales

Las pruebas unitarias y de integración se ejecutan automáticamente en GitHub Actions mediante el workflow Run Unit Tests. En la siguiente imagen se observa que la tarea testDebugUnitTest finalizó con BUILD SUCCESSFUL, lo que indica que todas las pruebas pasaron:

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/eb6d0bd2-9254-4264-81af-b5da0a6f6601" />

Las pruebas E2E de interfaz (PE-004, PE-005 y PE-006 de la HU02) se implementaron con Espresso y se ejecutaron con la tarea de Gradle connectedDebugAndroidTest. Para verificar la compatibilidad, se corrieron en dos emuladores: Android 13 (API 33) y Android 15 (API 35). Las pruebas usan un servidor simulado (MockWebServer), por lo que sus resultados no dependen del estado ni de los datos del backend. A continuación se encuentran los reportes generados por Gradle para cada dispositivo:

Reporte E2E – Pixel 6, Android 13 (API 33) [android13_api33](https://uniandes-my.sharepoint.com/:f:/g/personal/w_castroj_uniandes_edu_co/IgC_SI9YjGwHQqzj0bEozA4BAXACsDjRCXtIegufQVz5I24?e=GZthvQ)

Reporte E2E – Pixel 8, Android 15 (API 35) [android15_api35](https://uniandes-my.sharepoint.com/:f:/g/personal/w_castroj_uniandes_edu_co/IgBOpCcK8eznTKn0ZE9E8wCWAUK7NzZjLO1SmAdbVTEWZg4?e=oD8VtU)

Reporte E2E – Nexus 6, Android 5.0 (API 21) [android5_api21](https://uniandes-my.sharepoint.com/:f:/g/personal/w_castroj_uniandes_edu_co/IgD0Dp5FyqzDSKzc9fxkiHzMAfFhqBMiZje5NRcs1iZs2f0?e=CadpUu)

En el siguiente enlace se encuentra el video de las pruebas manuales, con los casos ejecutados, sus resultados y la evidencia correspondiente:

[Ir a las grabaciones](https://uniandes-my.sharepoint.com/:f:/g/personal/w_castroj_uniandes_edu_co/IgDMIsGpJlH8S79PSx4_Fu2HAWsjsOqfP8HANSshVoHY_z0?e=ttDz4C)

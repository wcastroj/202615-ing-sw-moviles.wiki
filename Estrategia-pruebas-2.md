# Estrategia de pruebas

## Inventario

En el siguiente link podrá descargar el inventario de la estrategia de pruebas del sprint 1 y 2:

[Estrategia de Pruebas para Sprint 1 y sprint 2.pdf](https://github.com/user-attachments/files/34888195/Estrategia.de.Pruebas.para.Sprint.1.y.sprint.2.pdf)



## Scripts / Casos de prueba en Espresso implementados

[Script Album Unitarias](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/network/AlbumParserTest.kt)

[Script Album Detail Unitarias](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/network/AlbumDetailParserTest.kt)

[ Script Performer Unitarias](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/network/PerformerParserTest.kt)

[ Script Performe Detail Unitarias](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/network/PerformerDetailParserTest.kt)

[Script Comment Album Unitarias](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/ui/widgets/AddCommentWidgetTest.kt)

[Script Album Integracion](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/repositories/AlbumRepositoryTest.kt)

[Script Album Detail Integracion](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/repositories/AlbumDetailRepositoryTest.kt)

[Script Performer Integracion](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/repositories/PerformerRepositoryTest.kt)

[Script Peformer Detail Integracion](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/repositories/PerformerDetailRepositoryTest.kt)

[Script Comment Album Integracion](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/test/java/com/example/vinyls_application/repositories/AlbumCommentRepositoryTest.kt)


[Script Album Detail E2E](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/androidTest/java/com/example/vinyls_application/e2e/AlbumDetailE2ETest.kt)

[Script Album E2E](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/androidTest/java/com/example/vinyls_application/e2e/AlbumListTest.kt)

[Script Performer E2E](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/androidTest/java/com/example/vinyls_application/e2e/PerformerListTest.kt)

[Script Performer Detail E2E](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/androidTest/java/com/example/vinyls_application/e2e/PerformerDetailTest.kt)

[Script Album Comment E2E](https://github.com/wcastroj/202615-ing-sw-moviles/blob/develop/app/src/androidTest/java/com/example/vinyls_application/e2e/AlbumCommentE2ETest.kt)


## Reportes de defectos

Durante la ejecución de la estrategia de pruebas correspondiente a esta entrega, no se identificaron defectos ni incidentes. Todas las pruebas planificadas se completaron exitosamente, confirmando la estabilidad y el correcto funcionamiento de los componentes evaluados bajo los escenarios definidos.

## Resultados de ejecución de pruebas

### Pruebas unitarias

Estas pruebas se realizaron de forma incremental durante el desarrollo de cada historia de usuario, cubriendo tanto los flujos principales como los escenarios de error y posibles casos frontera mediante el uso de mocks. Adicionalmente, el equipo cuenta con un Action que ejecuta automáticamente toda la suite de pruebas antes de permitir cualquier merge hacia la rama develop, garantizando que solo se integre código validado y estable. A continuación, se puede acceder al [enlace](/wcastroj/202615-ing-sw-moviles/actions/workflows/pull-request-to-develop.yml) para consultar el historial y los resultados de ejecución.

<img width="auto" height="auto" alt="imagen" src="https://github.com/user-attachments/assets/5da681fc-168f-4955-ab7c-99ca8caef305" />


### Pruebas de integración

Las pruebas de integración se enfocaron en validar la correcta comunicación y el flujo de datos entre los componentes clave de la aplicación. Específicamente, estas pruebas se implementaron y ejecutaron sobre las clases encargadas de la gestión de la información, las cuales pueden ser consultadas en el directorio de [repositorios](/wcastroj/202615-ing-sw-moviles/tree/develop/app/src/test/java/com/example/vinyls_application/repositories). Al igual que la suite anterior, estas pruebas están configuradas para ejecutarse de manera automática dentro del mismo Action, garantizando que la integración de los módulos se mantenga estable y funcional antes de aprobar cualquier cambio hacia la rama develop.

<img width="auto" height="auto" alt="imagen" src="https://github.com/user-attachments/assets/5da681fc-168f-4955-ab7c-99ca8caef305" />

### Pruebas E2E

...

> [!NOTE]
> Estas pruebas se realizaron en los siguientes emuladores y en los dispositivos físicos:
> 
> Nexus 5 API 22
> 
> Nexus 6 API 21
> 
> Pixel 6 API 33
> 
> Pixel 8 API 35
> 

### Pruebas manuales

En el siguiente enlace se encuentran los videos de las pruebas manuales de acuerdo con la estrategia de pruebas, sus casos ejecutados y la evidencia correspondiente.

[Ir a las grabaciones](https://uniandes-my.sharepoint.com/:f:/g/personal/w_castroj_uniandes_edu_co/IgDgDWjiOz8MSb6PlL-pUoMQATMWvur011UyDaIgdU3hK-M?e=ePWE6I)

> [!NOTE]
> Estas pruebas se realizaron en un dispositivo físico Xiaomi POCO X6 5G - Android v15 AQ3A.240912.001 - 8GB RAM.



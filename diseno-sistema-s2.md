# Arquitectura del sistema para el Sprint 2

Aquí se consolidan los diferentes modelos de arquitectura empleados para el Sprint 1.

## Diagrama de contexto

<img width="auto" height="auto" alt="Modelo de contexto Login-HU03-HU04-HU07" src="https://github.com/user-attachments/assets/d1b0062d-9884-452e-b922-8d25d2c5a634" />

---

## Diagrama de clases

Los siguientes diagramas representan una arquitectura MVVM estructurada y desacoplada, donde la capa de presentación (UI, con Fragments y widgets personalizados) observa reactivamente el estado expuesto mediante LiveData por los ViewModels, separando la vista del ciclo de vida y la lógica de negocio. Los ViewModels delegan la obtención y mutación de datos al patrón Repository (para este sprint PerformerRepository), el cual actúa como fuente única de verdad y abstrae la procedencia de la información. Por su parte, el repositorio interactúa con el Service Adapter (NetworkServiceAdapter), un Singleton sobre Volley que centraliza las peticiones HTTP REST hacia los endpoints del backend y transforma las respuestas JSON en Models de dominio fuertemente tipados (Album, Performer, Comment). Finalmente, la vinculación visual incorpora Adapters basados en RecyclerView desacoplados como RelatedAlbumsAdapter garantizando un reciclaje eficiente de vistas para la navegación y presentación fluida de colecciones.

> [!WARNING]
> Estos diagramas se encuentran acotados a cada historia de usuario, por lo que si se contempla una clase abstraída (solamente con su nombre), puede revisar en detalle su implementación en [los diagramas del sprint anterior](diseno-sistema).

### Login

<img width="auto" height="auto" alt="Diagrama de clases Login" src="https://github.com/user-attachments/assets/6c4ead39-493f-46c8-a64b-2ad862b3baa9" />

### HU03

<img width="auto" height="auto" alt="Diagrama de clases HU03" src="https://github.com/user-attachments/assets/a3fb7c04-b1b0-4f59-9f59-c7ca087f8300" />


### HU04

<img width="auto" height="auto" alt="Diagrama de clases HU04" src="https://github.com/user-attachments/assets/cf7ba9cd-9a9d-4ea7-ad89-640d29b10229" />


### HU07

<img width="auto" height="auto" alt="Diagrama de clases HU07" src="https://github.com/user-attachments/assets/4090d1bb-d300-4158-a3ad-c17549e01acd" />

 
### Presentación: 

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/f0178fb4-bb02-475c-a361-2cebd2023e25" />

 
Este diagrama corresponde a la View y al ViewModel de MVVM. Cada pantalla de la app es un Fragment («view») con su propio ViewModel («viewmodel»). 

El Fragment observa los LiveData que expone el ViewModel y se actualiza cuando cambian. También le pasa las acciones del usuario, como cargar datos o guardar un formulario. 

El ViewModel no tiene ninguna referencia al Fragment. Por eso su estado sobrevive a cambios de configuración, como la rotación del dispositivo. 

Los ViewModels no llaman a la API directamente: obtienen y envían datos solo a través de un Repository del diagrama de Capa de datos. 

 

### Capa de datos: Repository y Service Adapter 
<img width="auto" height="auto" alt="Diagrama en blanco (3)" src="https://github.com/user-attachments/assets/ee77c09a-2543-4a48-ba2e-8bebb61092e8" />

 
Este diagrama muestra cómo la app obtiene y envía información a la API REST. 

Repository: los repositorios son la única fuente de datos para los ViewModels

Service Adapter: NetworkServiceAdapter es la única clase que se comunica con la API. Conoce la URL base, hace las peticiones HTTP y convierte las respuestas JSON en objetos del diagrama de Modelos. Es un Singleton, para que toda la app comparta una sola cola de peticiones.  

### Modelos: 

<img width="1298" height="654" alt="image" src="https://github.com/user-attachments/assets/9df4a938-61c6-412b-99db-582071865a20" />


---

## Diagrama GUI

<img width="auto" height="auto" alt="Modelo GUI HU01-HU02" src="https://github.com/user-attachments/assets/af697bc2-d9e9-414f-9ae9-c31308cf14c4" />

<img width="auto" height="auto" alt="Modelo GUI HU03-HU04" src="https://github.com/user-attachments/assets/b8e2a87c-895e-42a7-bf5c-d3f7a21648bc" />


## Diagrama de componentes

<img width="auto" height="auto" alt="Captura de pantalla 2026-11-08 153421" src="https://github.com/user-attachments/assets/99d4b25f-beb8-4c8c-914f-b5a544b272f7" />


## Diagrama de paquetes
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/22648231-d0b8-4074-b793-03f3c0f5e43e" />
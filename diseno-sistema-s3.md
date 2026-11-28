# Arquitectura del sistema para el Sprint 3

Aquí se consolidan los diferentes modelos de arquitectura empleados para los 3 sprints.

## Diagrama de contexto

<img width="auto" height="auto" alt="Modelo de contexto Login-HU03-HU04-HU07" src="https://github.com/user-attachments/assets/d1b0062d-9884-452e-b922-8d25d2c5a634" />

---

## Diagrama de clases

Los siguientes diagramas representan una arquitectura MVVM estructurada y desacoplada, donde la capa de presentación (UI, con Fragments y widgets personalizados) observa reactivamente el estado expuesto mediante LiveData por los ViewModels, separando la vista del ciclo de vida y la lógica de negocio. Los ViewModels delegan la obtención y mutación de datos al patrón Repository (para este sprint PerformerRepository), el cual actúa como fuente única de verdad y abstrae la procedencia de la información. Por su parte, el repositorio interactúa con el Service Adapter (NetworkServiceAdapter), un Singleton sobre Volley que centraliza las peticiones HTTP REST hacia los endpoints del backend y transforma las respuestas JSON en Models de dominio fuertemente tipados (Album, Performer, Comment). Finalmente, la vinculación visual incorpora Adapters basados en RecyclerView desacoplados como RelatedAlbumsAdapter garantizando un reciclaje eficiente de vistas para la navegación y presentación fluida de colecciones.

> [!WARNING]
> Estos diagramas se encuentran acotados a cada historia de usuario, por lo que si se contempla una clase abstraída (solamente con su nombre), puede revisar en detalle su implementación en los diagramas de los sprint anteriores, [Sprint 1](diseno-sistema) y [Sprint 2](diseno-sistema-s2).

### Login

<img width="auto" height="auto" alt="Diagrama de clases Login" src="https://github.com/user-attachments/assets/6c4ead39-493f-46c8-a64b-2ad862b3baa9" />

### HU03

<img width="auto" height="auto" alt="Diagrama de clases HU03" src="https://github.com/user-attachments/assets/a3fb7c04-b1b0-4f59-9f59-c7ca087f8300" />


### HU04

<img width="auto" height="auto" alt="Diagrama de clases HU04" src="https://github.com/user-attachments/assets/cf7ba9cd-9a9d-4ea7-ad89-640d29b10229" />


### HU07

<img width="auto" height="auto" alt="Diagrama de clases HU07" src="https://github.com/user-attachments/assets/4090d1bb-d300-4158-a3ad-c17549e01acd" />

---

## Diagrama GUI

<img width="auto" height="auto" alt="Modelo GUI HU01-HU02" src="https://github.com/user-attachments/assets/af697bc2-d9e9-414f-9ae9-c31308cf14c4" />

<img width="auto" height="auto" alt="Modelo GUI HU03-HU04" src="https://github.com/user-attachments/assets/b8e2a87c-895e-42a7-bf5c-d3f7a21648bc" />


## Diagrama de componentes

<img width="auto" height="auto" alt="Diagrama componentes" src="https://github.com/user-attachments/assets/a3d97787-cb91-4e18-b522-728ea8eec2ae" />



## Diagrama de paquetes
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/44aeba71-5831-4323-bb72-8be0794bf752" />

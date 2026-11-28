# Arquitectura del sistema para el Sprint 3

Aquí se consolidan los diferentes modelos de arquitectura empleados para los 3 sprints.

## Diagrama de contexto

<img width="auto" height="auto" alt="Modelo de contexto HU05-HU06-HU08-HU09 drawio" src="https://github.com/user-attachments/assets/dbe18d8c-9079-4e10-8ad8-483fde97b1c3" />

---

## Diagrama de clases

Los siguientes diagramas representan una arquitectura MVVM estructurada y desacoplada, donde la capa de presentación (UI, con Fragments y widgets personalizados) observa reactivamente el estado expuesto mediante LiveData por los ViewModels, separando la vista del ciclo de vida y la lógica de negocio. Los ViewModels delegan la obtención y mutación de datos al patrón Repository, el cual actúa como fuente única de verdad y abstrae la procedencia de la información. Por su parte, el repositorio interactúa con el Service Adapter (NetworkServiceAdapter), un Singleton sobre Volley que centraliza las peticiones HTTP REST hacia los endpoints del backend y transforma las respuestas JSON en Models de dominio fuertemente tipados. Finalmente, la vinculación visual incorpora Adapters basados en RecyclerView desacoplados garantizando un reciclaje eficiente de vistas para la navegación y presentación fluida de colecciones.

> [!WARNING]
> Estos diagramas se encuentran acotados a cada historia de usuario, por lo que si se contempla una clase abstraída (solamente con su nombre), puede revisar en detalle su implementación en los diagramas de los sprint anteriores, [Sprint 1](diseno-sistema) y [Sprint 2](diseno-sistema-s2).

### HU05

<img width="auto" height="auto" alt="Diagrama de clases HU05" src="https://github.com/user-attachments/assets/f4418bf3-1333-4e71-bc70-d88f1e6c7ddd" />


### HU06

<img width="auto" height="auto" alt="Diagrama de clases HU06" src="https://github.com/user-attachments/assets/3813ea69-d89f-4ea2-a55d-648ae3ad8776" />


### HU08
<img width="auto" height="auto" alt="Diagrama de clases HU08" src="https://github.com/user-attachments/assets/f82f06e4-28d7-4314-8b02-20ba9903cb65" />



### HU09

<img width="auto" height="auto" alt="Diagrama de clases HU09" src="https://github.com/user-attachments/assets/d804c521-6e7c-44ad-9f5c-03b396a257c2" />


---

## Diagrama GUI

<img width="auto" height="auto" alt="Modelo GUI HU01-HU02" src="https://github.com/user-attachments/assets/af697bc2-d9e9-414f-9ae9-c31308cf14c4" />

<img width="auto" height="auto" alt="Modelo GUI HU03-HU04" src="https://github.com/user-attachments/assets/b8e2a87c-895e-42a7-bf5c-d3f7a21648bc" />

<img width="auto" height="auto" alt="Modelo GUI HU05-HU09" src="https://github.com/user-attachments/assets/47ac5639-4898-4642-b2c8-355d6d5d5726" />


## Diagrama de componentes


<img width="auto" height="auto" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/a7d78110-df11-43cf-8cda-3224bbf22700" />


## Diagrama de paquetes
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/44aeba71-5831-4323-bb72-8be0794bf752" />

# Arquitectura del sistema para el Sprint 1

Aquí se consolidan los diferentes modelos de arquitectura empleados para el Sprint 1.

## Diagrama de contexto
<img width="auto" height="auto" alt="Modelo de contexto HU01-HU02" src="https://github.com/user-attachments/assets/615cf584-e4df-46a9-beac-6c00fc27924e" />

---

## Diagrama de clases

Estos diagramas representan una arquitectura MVVM estructurada y desacoplada, donde la capa de presentación (UI, con Fragments y widgets personalizados) observa reactivamente el estado expuesto mediante LiveData por los ViewModels, separando la vista del ciclo de vida y la lógica de negocio. Los ViewModels delegan la obtención y mutación de datos al patrón Repository (con AlbumRepository), el cual actúa como fuente única de verdad y abstrae la procedencia de la información. Por su parte, el repositorio interactúa con el Service Adapter (NetworkServiceAdapter), un Singleton sobre Volley que centraliza las peticiones HTTP REST hacia los endpoints del backend y transforma las respuestas JSON en Models de dominio fuertemente tipados (Album, Performer, Comment). Finalmente, la vinculación visual incorpora Adapters basados en RecyclerView encapsulados mediante CatalogAdapter dentro de CatalogListWidget garantizando un reciclaje eficiente de vistas para la navegación y presentación fluida de colecciones.

## HU001

<img width="auto" height="auto" alt="Diagrama de clases HU01" src="https://github.com/user-attachments/assets/7f5223a5-a54a-41bf-87ca-195632a8eb0c" />


## HU002

<img width="auto" height="auto" alt="Diagrama de clases HU02" src="https://github.com/user-attachments/assets/1aa55ff9-4436-43c0-a703-ae0f09c44569" />

---

## Diagrama GUI
<img width="auto" height="auto" alt="Modelo GUI HU01-HU02" src="https://github.com/user-attachments/assets/e0ee62fd-76be-4ff4-ae2e-60e746a56846" />

## Diagrama de componentes

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/a63ccb53-72cc-4b40-9683-3b12d3053bef" />

## Diagrama de paquetes
<img width="auto
" height="auto" alt="image" src="https://github.com/user-attachments/assets/73c5bfb7-d4d1-4850-b3ff-fede306fe1a4" />






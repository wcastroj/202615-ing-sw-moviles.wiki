# Arquitectura del sistema para el Sprint 2

Aquí se consolidan los diferentes modelos de arquitectura empleados para el Sprint 1.

## Diagrama de contexto
<img width="auto" height="auto" alt="Modelo de contexto HU01-HU02" src="https://github.com/user-attachments/assets/615cf584-e4df-46a9-beac-6c00fc27924e" />

---

## Diagrama de clases
Diagrama de clases 
La aplicación sigue el patrón MVVM, complementado con los patrones Repository y Service Adapter. Para facilitar la lectura, el modelo de clases se divide en tres diagramas, uno por capa: Presentación, Capa de datos y Modelos. 

Los tres diagramas forman un único modelo 

Las dependencias van siempre en un solo sentido: 

Presentación (View → ViewModel) → Capa de datos (Repository → Service Adapter) → API REST 

Las tres capas usan las clases del diagrama de Modelos, y ninguna capa conoce a la que está por encima. 

 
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
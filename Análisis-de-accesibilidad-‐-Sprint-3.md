# Análisis de Accesibilidad

**Herramienta:** Google Accessibility Scanner (Accessibility Testing Framework)  

## Resumen Ejecutivo y Trazabilidad de los 4 Escaneos

A lo largo de la auditoría se evaluaron **3 paquetes** generados con Google Accessibility Scanner, correspondientes a **3 barridos distintos** realizados después de cada mitigación de hallazgos de accesibilidad.

| Iteración | Archivo analizado | Pantallas | Pantallas en `No suggestions` | Total de hallazgos | Variación vs. base | Reporte completo |
|---|---|---:|---:|---:|---:|---:|
| **Escaneo 1 (Línea base)** | `Escaneo 1` | 25 | 0 | **260** | — | [Descargar reporte](/wcastroj/202615-ing-sw-moviles/releases/tag/3.0.0/download/3.0.0/Escaneo.1.de.accesibilidad.zip) |
| **Escaneo 2** | `Escaneo 2` | 20 | 3 (`1`, `10`, `17`) | **88** | **−66.2%** | [Descargar reporte](/wcastroj/202615-ing-sw-moviles/releases/tag/3.0.0/download/3.0.0/Escaneo.2.de.accesibilidad.zip) | 
| **Escaneo 3** | `Escaneo 3` | 24 | 5 (`1`, `13`, `15`, `16`, `17`) | **92** | **−64.6%** | [Descargar reporte](/wcastroj/202615-ing-sw-moviles/releases/tag/3.0.0/download/3.0.0/Escaneo.3.de.accesibilidad.zip) |
| **Escaneo 4** | `Escaneo 4` | 14 | 5 | **69** | **73.5%** | [Descargar reporte](/wcastroj/202615-ing-sw-moviles/releases/tag/3.0.0/download/3.0.0/Escaneo.4.de.accesibilidad.zip) |

> [!NOTE]
> Aunque el conteo nominal pasó de **88** (Barrido 2) a **92** (Barrido 3), en el Barrido 3 se escanearon **4 pantallas adicionales** (24 vs. 20), aumentaron las pantallas sin hallazgos de 3 a **5**, y desaparecieron por completo los errores reales de contraste en formularios, mensajes de errores, contadores y ripple de navegación.

---

## 2. Evolución Cuantitativa por Categoría

| Categoría de hallazgo | Barrido 1 (25 pant.) | Barrido 2 (20 pant.) | Barrido 3 (24 pant.) | Tendencia y causa principal en el último barrido |
|---|---:|---:|---:|---|
| **Text contrast** | 89 | 17 | **4** | Bajó **95.5%**. Los 4 restantes son artefactos de transición/scroll sobre portadas. |
| **Touch target** | 42 | 2 | **6** | Bajó **85.7%**. Todos los botones visibles cumplen ≥ 48dp; los 6 son tarjetas recortadas (`6dp`/`24dp`) al borde del scroll. |
| **Image contrast** | 12 | 9 | **5** | 4 en `imgCover` sobre `#F3E8FF` (ya mitigados en post-ronda 3) + 1 captura en transición. |
| **Item descriptions** | 14 | 1 | **1** | Solo `"5/5"` repetido en `CommentCardWidget` (ya mitigado en post-ronda 3). |
| **Editable item label** | 0 | 0 | **3** | Introducido por `a1a707d` (`DropdownListWidget`); ya corregido en `0e0ca42`. |
| **Unexposed Text** | 17 | 11 | **24** | Principalmente OCR en portadas/transiciones, 3 del dropdown (`0e0ca42`) y 2 de `etCover` (`41d3cb1`). |
| **Text Scaling** | 86 | 48 | **49** | 48 de las 4 pestañas de `BottomNavigationView` (12 pantallas) + 1 popup nativo. |
| **Total** | **260** | **88** | **92** | **−168 hallazgos** frente a la línea base inicial. |

---

## 3. Detalle por Barrido y Mitigaciones Aplicadas

### 3.1 Barrido 1 — Línea Base (`260` hallazgos en 25 pantallas)
Principales problemas detectados:
- **Áreas táctiles insuficientes (`42`):** `btnReturn` en `44dp × 44dp`, `btnRoleEnter` en `34dp` de alto y `btnAction` en `32dp` de alto fijo.
- **Contraste insuficiente (`89` texto, `12` imagen):**
  - Pestañas inactivas de navegación (`#B3FFFFFF` sobre `#7C3AED` → **3.58:1**).
  - `txtDetail` en tarjetas (`#888888` sobre `#FFFFFF` → **3.54:1**) y descripción en `InformationWidget` (`#757575` sobre `#FDF7FF` → **4.37:1**).
  - Hints de formularios (`#938F96` → **3.18:1**), flechas de dropdown (`#A9A8AA` → **2.37:1**), contadores (`#757179`/`#767379` → **4.33–4.43:1**) y mensajes de error (`#CF6679` sobre `#F6ECFD` → **3.15:1**).
- **Escalado de texto (`86`):** altura fija `32dp` en `btnAction` y `60dp` en barra inferior, más el aviso de ancho fijo de `BottomNavigationView`.
- **Descripciones duplicadas y etiquetado (`14` + `17`):** `"Explorar →"` repetido entre tarjetas, títulos `"Artistas"` / `"Coleccionistas"` idénticos a los tabs de navegación y campos sin `labelFor`.

**Mitigaciones aplicadas (commits `32611f8`..`1fe6790`):**
- Ampliación de `btnReturn` a `48dp × 48dp` ([header_widget.xml](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/res/layout/header_widget.xml)), `btnRoleEnter` a `minHeight="48dp"` ([widget_role_card.xml](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/res/layout/widget_role_card.xml)) y `btnAction` a `wrap_content` con `minHeight="48dp"` e insets (`8dp`) manteniendo su aspecto visual ([catalog_card_widget.xml](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/res/layout/catalog_card_widget.xml)).
- Eliminación de la flecha decorativa en `"Explorar"` y asignación de `contentDescription` único por tarjeta ([CatalogCardWidget.kt](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/java/com/example/vinyls_application/ui/widgets/CatalogCardWidget.kt)).
- Elevación de contraste en `navigation_widget_item_color.xml` (`#E6FFFFFF`, **4.94:1**), `txtDetail` y `InformationWidget` (`#5F5F6B`, **5.97–6.30:1**), hints/contadores/flechas (`@color/form_text_secondary`) y errores (`@color/form_error`, `#B00020`, **6.40:1** sobre `#F6ECFD`) en [colors.xml](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/res/values/colors.xml) y [themes.xml](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/res/values/themes.xml).
- Diferenciación de títulos (`"Catálogo de Artistas"`, `"Catálogo de Coleccionistas"`), `accessibilityHeading="true"` y vinculación `labelFor` en formularios.
- Cambio de `NavigationWidget.Text` a `12dp` para probar la mitigación del aviso de ancho fijo.

---

### 3.2 Barrido 2 — Primera Validación (`88` hallazgos en 20 pantallas)
**Mejoras confirmadas:** `LoginFragment` y `AssociateAlbumFragment` alcanzaron `No suggestions`; desaparecieron los hallazgos de área táctil en `btnReturn`, `btnRoleEnter` y `btnAction` visibles, `txtDetail`, `textinput_counter`, `textinput_error`, `InformationWidget` y títulos duplicados.

**Hallazgos detectados en este barrido:**
1. **Regresión introducida (`48` hallazgos):** cambiar `12sp` → `12dp` en `NavigationWidget.Text` provocó el aviso *"This item's text size unit is dip. This text is small..."* en los 4 ítems de la barra en 12 pantallas.
2. **Contraste en ripple de navegación (`3.07:1`):** el ripple blanco `#33FFFFFF` aclaraba `#7C3AED` a `#A87CF3` al presionar una pestaña.
3. **Borde `#A9A8AA` (`2.37:1`) en formularios sin foco:** aunque el hint estaba en `#5F5F6B`, el borde por defecto de `OutlinedBox` seguía en `#A9A8AA` e ingresaba al muestreo del escáner.
4. **Descripción duplicada en `btnAssociateTrack`:** `"Asociar Canción"` coincidía con el título del encabezado.
5. **Lectura OCR en `etCover`:** la elipsis Unicode `…` en `"Ej: https://…/portada.jpg"` se leía como `ll..`.

**Mitigaciones aplicadas (commits `3562c5d`..`cd90ab1`):**
- Reversión de `NavigationWidget.Text` a `12sp` para recuperar el escalado de fuente del sistema y eliminar los 48 avisos de unidad `dp`.
- Ripple oscuro `#332E1065` en [navigation_widget.xml](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/res/layout/navigation_widget.xml).
- Selector [form_box_stroke_color.xml](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/res/color/form_box_stroke_color.xml) (`#7C3AED` con foco, `#5F5F6B` sin foco) aplicado en `FormField` y `FormField.Dropdown`.
- Renombrado de `associate_track_button` a `"Guardar Canción"` y ajuste de `album_create_cover_hint`.

---

### 3.3 Barrido 3 — Segunda Validación tras Merge (`92` hallazgos en 24 pantallas)
**Mejoras confirmadas:** 5 pantallas sin hallazgos (`report1`, `report13` —`AssociateTrackFragment`—, `report15`, `report16`, `report17`); desaparecieron todos los contrastes `#A9A8AA` en formularios y flechas de dropdown, así como el contraste durante el ripple.

**Nuevos hallazgos y residuales identificados:**
1. **`Editable item label` (`3`) + `Unexposed Text` (`3`) en `autoCompleteTextView`:** introducidos por el merge `a1a707d` desde `develop`, que asignó `contentDescription` sobre el campo editable de `DropdownListWidget`.
2. **`Image contrast` en `imgCover` (`4`):** al haber agregado `contentDescription` a `imgCover`, las carátulas con fondo blanco (como *A Night at the Opera*) contrastaban en **1.18:1** contra el `#F3E8FF` del contenedor de placeholder.
3. **`Item descriptions` en comentarios (`1`):** dos comentarios con calificación `"5/5"` compartían texto locutable idéntico.
4. **`Unexposed Text` en `etCover` (`2`):** el prefijo `https://` seguía produciendo falsos positivos de OCR (`https://lejemplo.com`).

**Mitigaciones aplicadas (commits `0e0ca42`..`41d3cb1`):**
- Eliminación de `contentDescription` sobre `autoCompleteTextView` y de `android:labelFor` estático cuando la etiqueta está oculta ([DropdownListWidget.kt](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/java/com/example/vinyls_application/ui/widgets/DropdownListWidget.kt), [dropdown_list_widget.xml](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/res/layout/dropdown_list_widget.xml)).
- Retiro de `contentDescription` redundante en `imgCover` ([CatalogCardWidget.kt](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/java/com/example/vinyls_application/ui/widgets/CatalogCardWidget.kt)).
- Asignación de `contentDescription` único en [CommentCardWidget.kt](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/java/com/example/vinyls_application/ui/widgets/CommentCardWidget.kt) combinando calificación y comentario.
- Simplificación de `album_create_cover_hint` a `"Ej: www.ejemplo.com/portada.jpg"` ([strings.xml](file:///c:/Users/WILLIAM/StudioProjects/202615-ing-sw-moviles/app/src/main/res/values/strings.xml)).

---

## 4. Hallazgos Residuales No Accionables / Limitaciones del Escáner

1. **Limitación estructural de `BottomNavigationView` (`48` hallazgos de `Text Scaling`):**  
   Material `BottomNavigationMenuView` asigna ancho fijo en píxeles a cada pestaña (`albumFragment`, `navigation_albums`, `navigation_artists`, `navigation_collectors`). Con `12sp` el escáner reporta `ViewGroup has a fixed width`; con `12dp` reporta `text size unit is dip`. Se conservó `12sp` porque respeta el escalado de fuente real del usuario y mantiene compatibilidad con `NavigationWidgetTest`.
2. **Artefactos de captura durante transiciones y scroll:**  
   - Capturas tomadas en medio de animaciones *cross-fade* de navegación o carga (`screen10`, `screen18`, `screen24` del Barrido 3) donde aparecen vistas de pantallas anteriores detrás del fragmento activo.
   - Tarjetas parcialmente recortadas a `6dp` o `24dp` en el borde inferior de la lista sobre la barra de navegación (`screen2`, `screen5`, `screen14`).
3. **OCR sobre imágenes externas de álbumes (`Unexposed Text`):**  
   Texto impreso dentro del arte gráfico de portadas externas (`AMERICA`, `OUCANDO`, `blades`, `ANIN`).
4. **Popup nativo de `ExposedDropdownMenu` (`1` hallazgo en `screen21`):**  
   Contenedor interno `ListPopupWindow` de Android cuando el menú desplegable está abierto.

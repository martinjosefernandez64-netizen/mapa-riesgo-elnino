# Red Vial de Santa Fe: Tramos Críticos ante Emergencia Climática (Fenómeno El Niño)

Visor cartográfico estático en HTML/JavaScript (Leaflet) para visualizar tramos críticos de rutas (niveles de riesgo climático **4** y **5**) sobre una capa de red vial de contexto, clasificados por tipo de calzada y con información operativa orientada a la gestión pública[cite: 1].

## Características principales

* **Focalización en tramos críticos:** Resalta los tramos con **riesgo alto (nivel 4)** y **riesgo muy alto (nivel 5)** sobre una red vial de referencia en tono neutro para conservar el contexto territorial sin saturar el navegador[cite: 1].
* **Clasificación por tipo constructivo de calzada (`CLASE`):**
  * **Pavimentado / Asfalto:** Línea continua.
  * **Mejorado / Ripio:** Línea discontinua.
  * **Calzada natural:** Línea punteada.
* **Mapa base administrativo:** Utiliza mapas base con límites y etiquetas de departamentos, distritos y localidades (*CARTO Voyager* por defecto, con opción de cambiar a *OpenStreetMap* desde el selector de capas).
* **Pop-ups informativos:** Al hacer clic sobre tramos de la red base o de riesgo crítico muestra datos operativos como ruta (`NOMBRE`), departamento (`DEPARTAMEN`), jurisdicción (`JURISDICCI`), tipo de calzada (`CLASE`), longitud del tramo (`LONG. TRAMO`) y referencia (`OBSERVACIO`).
* **Leyenda dinámica:** Calcula automáticamente el total de kilómetros por categoría de riesgo a partir de los GeoJSON cargados y muestra la simbología del tipo de calzada.

## Estructura del repositorio

```text
/
├── index.html                  # Visor web estático (HTML, CSS y JS con Leaflet)
├── data/
│   ├── red_base.geojson        # Red vial de contexto (EPSG:4326)
│   └── riesgo_critico.geojson  # Tramos con riesgo_max 4 y 5 (EPSG:4326)
└── README.md

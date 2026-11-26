# Operación Sur 2027 🏔️

Planificador interactivo del road trip familiar **Santiago → Osorno → Bariloche → Pucón → Santiago**
(2 familias · 9 personas · 10–14 días · salida 04:00).

## Qué hace

- **Mapa interactivo** con las rutas reales (OSRM), paradas, pasos fronterizos y todos los puntos del catálogo
  en capas por categoría (alojamiento / atracción / comida / combustible / extras).
- **Itinerario día a día** (10–14 días configurable) con la madrugada épica del día 1 y píldoras
  conectadas al catálogo.
- **Catálogo de 123 opciones** con fuentes reales: casas para 9 en Airbnb/Booking (o 2 cabañas por familia
  en el mismo recinto), termas con tarifas oficiales (CONAF/Pases Parques, Rutenica, Termas Martini),
  restaurantes top de TripAdvisor, combustible y peajes por tramo.
- **Presupuesto vivo**: cada ítem que se agrega suma al total (y se divide por persona/día/familia).
  Todos los precios son **editables** — al confirmar un precio real, se cambia en un clic.
- **Checklist fronterizo** (cédulas, padrón, seguro Mercosur, formulario de salida temporal…).
- El plan se guarda solo en el navegador y se comparte con **Compartir plan** (enlace con el plan incluido).

## Stack

HTML + Vue 3 (CDN) + Leaflet/OSM + OSRM — sin build, servible en GitHub Pages.

## Fuentes de precios (nov 2026)

Bencina (Bencina en Línea / YPF), peajes (Autofact/MOP), alojamiento (Airbnb, Booking, MercadoLibre,
Parairnos), termas y parques (CONAF/Pases Parques, Rutenica, Termas Martini, Catedral Alta Patagonia),
restaurantes (TripAdvisor/Turismocity). Precios de referencia — editables en la página.

## Actualización 26-nov-2026

- **Termas Geométricas pasó a llamarse Termas Martini** — tarifas oficiales 2026 por bloque de ingreso
  (termasmartini.cl): 10:00–11:00 $50.000/$40.000 · 11:00–17:00 $55.000/$45.000.
- **Tarifas CONAF/Pases Parques 2026**: P.N. Villarrica $5.000/$2.800 · P.N. Huerquehue $4.700/$3.200
  (parquenacionalhuerquehue.cl) · P.N. Conguillío $6.700/$3.400.
- **Tour Catedral (ascenso peatón ida y vuelta)**: ARS 36.000 oficial (catedralaltapatagonia.com/tarifas).
- **Nuevas opciones**: parapente tándem Pucón ($84.000), cabañas Entre Hualles y Pellines (Pucón,
  una por familia ≈ $135.000/noche), Il Veneto y El Patacón (Bariloche), lavandería de mitad de viaje.

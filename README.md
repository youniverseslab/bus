# 🌿 Ruta Verde · transporte público en Sevilla (no oficial)

Creada por un amante de la naturaleza y del transporte público.

Web app para el móvil que combina **buses del Consorcio de Transportes del Área de Sevilla, TUSSAM (bus y tranvía), Metro de Sevilla y Cercanías Renfe**.

- **Ruta**: indicas el origen y el destino, que pueden ser un pueblo, una parada o estación, una dirección o un sitio, o tu ubicación 📍. La app te propone rutas con transbordos, tramos a pie, tiempos, mapa y PDF. Ejemplo: Gelves → Alcalá de Guadaíra.
- **Líneas**: todas las de los cuatro operadores. Cada una tiene:
  - el horario, con la tabla del Consorcio al estilo de la web oficial o las horas en una parada concreta;
  - las paradas;
  - el mapa del recorrido;
  - la descarga del horario en PDF.
- **Llegar a la parada andando o en bici**, con una distancia máxima a elegir (10–30 min) para incluir paradas más lejanas, y enlace a la ruta en bici de Google Maps.
- **Conexiones con el resto de Andalucía**: trenes de Renfe (AVE, Larga y Media Distancia) y autobuses ALSA que pasan por el área de Sevilla. El transporte dentro de otras provincias está en preparación (la app enlaza a sus consorcios).
- **Paradas**: buscador, «cerca de mí» y mapa. Cada parada muestra las próximas salidas de todos los operadores y las conexiones cercanas.
- **Favoritos y recientes**: se guardan en el móvil. La app se puede instalar en la pantalla de inicio y funciona sin conexión con lo último consultado.

## De dónde salen los datos y cómo se actualizan

| Fuente | Uso |
|---|---|
| API abierta del Consorcio (`api.ctan.es`) | Se consulta en directo para las líneas, la tabla oficial, los directos entre localidades y el trazado de las líneas |
| GTFS unificado del Consorcio (`api.ctan.es/v1/datos/UNIFICADO/gtfs.zip`) | Planificador |
| GTFS TUSSAM y Metro (espejo de MobilityData del Punto de Acceso Nacional) | Planificador |
| GTFS Renfe Cercanías (`ssl.renfe.com`, núcleo de Sevilla) | Planificador |
| GTFS Renfe AVE/Larga/Media Distancia (`ssl.renfe.com`) y ALSA (MobilityData/NAP) | Planificador: sólo los viajes que pasan por el área de Sevilla, recortados a Andalucía |

Los horarios se actualizan solos **cada día**: se descargan los GTFS, se genera la red de paradas, las líneas y los horarios de las próximas 3 semanas, y la web se vuelve a publicar con los datos nuevos.

Si una fuente falla, se mantienen los datos anteriores. Si un operador deja de publicar fechas (por ejemplo, el Metro tiene datos hasta el 31/12/2026), se usa su último horario del mismo día de la semana y la app avisa de que es un horario estimado.

## Estructura

- `index.html`: estructura de la página y estilos.
- `js/`: la aplicación, dividida por partes (base, buscar, navegacion, ruta, lineas, mapa, vistas, arranque). Se cargan en ese orden.
- `lugares.js`: lugares recomendados (ideas para salir).
- `lib/`: Leaflet 1.9.4 (mapa), jsPDF 2.5.1 y jsPDF-AutoTable 3.8.2 (PDF), copias de npm con sus licencias; antes venían de cdnjs. Solo las teselas del mapa (OpenStreetMap) siguen viniendo de fuera.
- `tests/`: pruebas automáticas que se pasan antes de publicar.
- `router.js`: el planificador de rutas (algoritmo RAPTOR, se ejecuta en el móvil).
- `tools/gtfs-core.js`: procesa los GTFS.
- `tools/build-data.mjs`: los descarga y escribe `data/`.
- `sw.js` y `manifest.webmanifest`: funcionamiento offline e instalación como app.

## Limitaciones

- Los horarios son los **programados**, no en tiempo real.
- Los transbordos andando se estiman en línea recta corregida, a unos 4,5 km/h.
- Esta app **no es oficial**. Ante cualquier duda, consulta https://siu.ctas.ctan.es o llama al 955 038 665.

## Calidad

Antes de publicar cualquier cambio, unas pruebas automáticas abren la web en un navegador y recorren las pantallas principales: portada, rutas de día y de noche, Líneas, Paradas, Mapa, Más y la versión en inglés. Si algo falla, el cambio no se publica.

## Licencia

El código de Ruta Verde es software libre: puedes usarlo, estudiarlo, modificarlo y compartirlo bajo los términos de la [GNU General Public License, versión 3 o posterior](LICENSE). Si distribuyes una versión modificada, también debe ser software libre bajo la misma licencia y con su código disponible.

Copyright © 2026 YOUNIVERSES. El nombre, el logotipo y la marca Ruta Verde y YOUNIVERSES no forman parte de la licencia: no se pueden usar sin permiso (por ejemplo, para presentar como oficial una versión modificada).

Lo de terceros conserva su propia licencia:

- `lib/`: Leaflet, jsPDF y jsPDF-AutoTable, con sus licencias en esa carpeta.
- Los horarios, paradas y líneas de `data/` salen de los datos abiertos de cada operador (tabla de fuentes de arriba) y siguen sus condiciones de uso. Los lugares (`data/pois.json`) y el mapa son © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL).

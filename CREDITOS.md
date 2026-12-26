# Ruta Verde · licencia y créditos

El código de Ruta Verde es software libre: puedes usarlo, estudiarlo, modificarlo y compartirlo bajo los términos de la [GNU General Public License, versión 3 o posterior](LICENSE). Si distribuyes una versión modificada, también debe ser software libre bajo la misma licencia y con su código disponible.

Copyright © 2026 YOUNIVERSES. El nombre, el logotipo y la marca Ruta Verde y YOUNIVERSES no forman parte de la licencia: no se pueden usar sin permiso (por ejemplo, para presentar como oficial una versión modificada).

Lo de terceros conserva su propia licencia:

- `lib/`: Leaflet, jsPDF y jsPDF-AutoTable, con sus licencias en esa carpeta.
- Los horarios, paradas y líneas de `data/` salen de los datos abiertos de cada operador (tabla de abajo) y siguen sus condiciones de uso. Los lugares (`data/pois.json`) y el mapa son © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL).

## Fuentes de los datos

| Fuente | Uso |
|---|---|
| API abierta del Consorcio (`api.ctan.es`) | Se consulta en directo para las líneas, la tabla oficial, los directos entre localidades y el trazado de las líneas |
| GTFS unificado del Consorcio (`api.ctan.es/v1/datos/UNIFICADO/gtfs.zip`) | Planificador |
| GTFS TUSSAM y Metro (espejo de MobilityData del Punto de Acceso Nacional) | Planificador |
| GTFS Renfe Cercanías (`ssl.renfe.com`, núcleo de Sevilla) | Planificador |
| GTFS Renfe AVE/Larga/Media Distancia (`ssl.renfe.com`) y ALSA (MobilityData/NAP) | Planificador: sólo los viajes que pasan por el área de Sevilla, recortados a Andalucía |

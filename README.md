# Disputa limítrofe del río Encuentro-Alto Palena

Líneas reclamadas por Chile y por Argentina entre los hitos 16 y 17 y el límite fijado por el laudo de 1966.

Todo en WGS 84 (EPSG:4326), coordenadas en orden longitud, latitud. Cada entidad está en GeoJSON y en shapefile, sola y dentro de la colección de su categoría; `kml/` trae el KML completo, con sus carpetas y estilos.

![Mapa de comprobación](comprobaciones/mapa.png)

## Trazados (líneas reclamadas por cada parte)

Colección: `geojson/altopalena_trazados.geojson` y `shp/altopalena_trazados.*`.

| Archivo (`geojson/trazados/` y `shp/trazados/`) | Entidad | Grupo | Medida |
| --- | --- | --- | --- |
| `limite_reclamado_por_chile` | Límite reclamado por Chile | Alto Palena | 68 km |
| `limite_reclamado_por_argentina` | Límite reclamado por Argentina | Alto Palena | 52 km |

## Límites (laudo, revisiones y frontera acordada)

Colección: `geojson/altopalena_limites.geojson` y `shp/altopalena_limites.*`.

| Archivo (`geojson/limites/` y `shp/limites/`) | Entidad | Grupo | Medida |
| --- | --- | --- | --- |
| `limite_nuevo_definido_en_1965_por_isabel_ii_del_reino_unido` | Límite nuevo definido en 1965 por Isabel II del Reino Unido | Alto Palena | 22 km |

Las medidas son geodésicas sobre el elipsoide WGS 84 y se calculan de las geometrías de este repositorio; miden estos contornos, no son cifras oficiales.

## Fuentes y método

- `kml/altopalena.kml` es el KML original del autor, tal como lo trazó; no se ajustó al relieve ni a otra base cartográfica.
- GeoJSON y shapefile se exportan de ese KML sin modificar la geometría; los puntos (lugares, hitos) quedan solo en el KML.

Las geometrías son una reconstrucción cartográfica y no tienen valor oficial.

## Regenerar

`scripts/armar_repo_conflicto.py` lee el KML y escribe todo lo demás, comprobando que cada shapefile se lea de vuelta igual. Sus rutas apuntan a la carpeta de trabajo original.

## Licencia

Apache 2.0.

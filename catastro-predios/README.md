# Predios y construcciones (catastro)

**English:** Parcels and buildings counts from cadastral data, Colombia

Datos abiertos publicados por [Aptología](https://www.aptologia.com) — servicio colombiano de búsqueda de vivienda. Página original del dataset: **[https://www.aptologia.com/estudios/catastro/predios/colombia](https://www.aptologia.com/estudios/catastro/predios/colombia)**

## Descripción (ES)
Número de predios y terrenos, año de construcción y área construida de vivienda. Cobertura: país, departamento, ciudad, barrio. Fuente: UAECD, IGAC.

- Cobertura geográfica: Colombia
- Cobertura temporal / corte: 2026-11-14
- Archivos: 5 CSV (2,641 filas en total)
- Variables: `lugar`, `nivel`, `metrica`, `segmento`, `periodo`, `valor`, `n`, `fuente`

## Description (EN)
Parcels and buildings counts from cadastral data, Colombia. Open data published by Aptología, a Colombian home-search service, built from the rental and for-sale listings it collects nightly from the main Colombian real-estate portals and agencies (deduplicated), and/or from official open cadastral data (UAECD Bogotá, IGAC and municipal cadastres). Figures are medians of **asking** prices, not signed contracts, and each row carries `n`, the number of listings or parcels behind it. Original page: https://www.aptologia.com/estudios/catastro/predios/colombia

## Metodología / Methodology
- Avisos de arriendo y venta recorridos cada noche en los principales portales e inmobiliarias de Colombia; un mismo inmueble publicado varias veces cuenta una sola vez (dirección, área, precio y huella de fotos).
- Es **precio pedido**, no precio firmado; el arriendo se toma sin administración cuando el aviso la separa. Se descartan precios o áreas imposibles.
- Se usa la **mediana**, no el promedio. Cada cifra trae `n`. Un lugar solo aparece con datos suficientes (15+ avisos por barrio; mínimos declarados en el catastro).
- Catastro: UAECD (Bogotá), IGAC (catastro multipropósito) y catastros de Medellín, Cartagena, Bucaramanga, Pereira y Floridablanca. Nunca se publican datos de un predio o propietario: solo agregados.
- No mide el precio final negociado, los inmuebles sin aviso en internet ni el estado de cada inmueble.
- Metodología completa: https://www.aptologia.com/datos/metodologia

## Archivos y fuente exacta / Files and exact source
| Archivo | URL de origen en aptologia.com | Nota de la fuente |
|---|---|---|
| `data/predios__colombia.csv` | https://www.aptologia.com/estudios/catastro/csv/predios/colombia | Fuente: Aptologia (https://www.aptologia.com) con datos del catastro (UAECD/IGAC). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/ano-construccion-mediano__bogota.csv` | https://www.aptologia.com/estudios/catastro/csv/ano-construccion-mediano/bogota | Fuente: Aptologia (https://www.aptologia.com) con datos del catastro (UAECD/IGAC). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/area-construida-vivienda__colombia.csv` | https://www.aptologia.com/estudios/catastro/csv/area-construida-vivienda/colombia | Fuente: Aptologia (https://www.aptologia.com) con datos del catastro (UAECD/IGAC). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/terrenos__colombia.csv` | https://www.aptologia.com/estudios/catastro/csv/terrenos/colombia | Fuente: Aptologia (https://www.aptologia.com) con datos del catastro (UAECD/IGAC). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/area-terreno-mediana__colombia.csv` | https://www.aptologia.com/estudios/catastro/csv/area-terreno-mediana/colombia | Fuente: Aptologia (https://www.aptologia.com) con datos del catastro (UAECD/IGAC). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |

## Licencia / License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Úsalo citando «Fuente: Aptología» con enlace a https://www.aptologia.com/estudios/catastro/predios/colombia.

## Cita sugerida / Suggested citation
Aptología (2026). Predios y construcciones (catastro) [dataset]. Aptología, Bogotá, Colombia. https://www.aptologia.com/estudios/catastro/predios/colombia. Licencia CC BY 4.0.

## Enlaces / Links
- Dataset: https://www.aptologia.com/estudios/catastro/predios/colombia
- Centro de datos de Aptología: https://www.aptologia.com/datos
- Metodología: https://www.aptologia.com/datos/metodologia
- Contacto: mauro@aptologia.com

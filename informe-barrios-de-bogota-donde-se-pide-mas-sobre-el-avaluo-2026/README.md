# Los 20 barrios de Bogotá donde se pide más sobre el avalúo catastral

**English:** The 20 Bogotá neighborhoods where asking prices exceed cadastral appraisal the most (2026)

Datos abiertos publicados por [Aptología](https://www.aptologia.com) — servicio colombiano de búsqueda de vivienda. Página original del dataset: **[https://www.aptologia.com/estudios/catastro/informe/barrios-de-bogota-donde-se-pide-mas-sobre-el-avaluo-2026](https://www.aptologia.com/estudios/catastro/informe/barrios-de-bogota-donde-se-pide-mas-sobre-el-avaluo-2026)**

## Descripción (ES)
Ranking con datos del catastro: 20 lugares de 450 en Bogotá. Cobertura: barrio. Fuente: Catastro (UAECD, IGAC, Medellín) procesado por Aptología.

- Cobertura geográfica: Bogotá, Colombia
- Cobertura temporal / corte: 2026-11-14
- Archivos: 1 CSV (20 filas en total)
- Variables: `puesto`, `lugar`, `valor`, `n`, `periodo`

## Description (EN)
The 20 Bogotá neighborhoods where asking prices exceed cadastral appraisal the most (2026). Open data published by Aptología, a Colombian home-search service, built from the rental and for-sale listings it collects nightly from the main Colombian real-estate portals and agencies (deduplicated), and/or from official open cadastral data (UAECD Bogotá, IGAC and municipal cadastres). Figures are medians of **asking** prices, not signed contracts, and each row carries `n`, the number of listings or parcels behind it. Original page: https://www.aptologia.com/estudios/catastro/informe/barrios-de-bogota-donde-se-pide-mas-sobre-el-avaluo-2026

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
| `data/barrios-de-bogota-donde-se-pide-mas-sobre-el-avaluo-2026.csv` | https://www.aptologia.com/estudios/catastro/informe/barrios-de-bogota-donde-se-pide-mas-sobre-el-avaluo-2026/datos.csv | Los 20 barrios de Bogotá donde se pide más sobre el avalúo catastral. Fuente: Aptologia (https://www.aptologia.com/estudios/catastro/informe/barrios-de-bogota-donde-se-pide-mas-sobre-el-avaluo-2026) con datos de UAECD/IGAC y Aptologia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |

## Licencia / License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Úsalo citando «Fuente: Aptología» con enlace a https://www.aptologia.com/estudios/catastro/informe/barrios-de-bogota-donde-se-pide-mas-sobre-el-avaluo-2026.

## Cita sugerida / Suggested citation
Aptología (2026). Los 20 barrios de Bogotá donde se pide más sobre el avalúo catastral [dataset]. Aptología, Bogotá, Colombia. https://www.aptologia.com/estudios/catastro/informe/barrios-de-bogota-donde-se-pide-mas-sobre-el-avaluo-2026. Licencia CC BY 4.0.

## Enlaces / Links
- Dataset: https://www.aptologia.com/estudios/catastro/informe/barrios-de-bogota-donde-se-pide-mas-sobre-el-avaluo-2026
- Centro de datos de Aptología: https://www.aptologia.com/datos
- Metodología: https://www.aptologia.com/datos/metodologia
- Contacto: mauro@aptologia.com

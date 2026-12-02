# Dashboard NOM-035: factores de riesgo psicosocial

Modelo de datos en Excel y Power Query, con un dashboard en Power BI, para consultar los resultados del cuestionario de factores de riesgo psicosocial por categoría, dominio, dimensión y cuestionario individual.

Los datos son 100% sintéticos y las unidades (UNIDAD ALFA a ÉPSILON) son ficticias. El modelo analítico se inspira en la estructura de la NOM-035-STPS-2018.

**Estado:** prototipo funcional. El modelo y la lógica de cálculo están completos; el diseño visual sigue en iteración.

## Qué contiene

- **BASE DE DATOS NOM 035.xlsx**: base maestra con las respuestas sintéticas (72 reactivos más datos demográficos) y los catálogos.
- **PQ NOM 035.xlsx**: modelo en Power Query. Toma la base maestra, aplica las reglas de calificación y genera las tablas de salida (OUT_) por categoría, dominio, dimensión, encuesta, controles y resultado general.
- **PROYECTO DASHBOARD NOM 035.pbip** y sus carpetas `.Report` y `.SemanticModel`: proyecto de Power BI en formato de texto, con el modelo, las medidas DAX y las páginas del reporte.
- **Docs_img**: capturas del dashboard.

## Páginas del dashboard

1. **Inicio:** navegación del reporte.
2. **Categorías:** distribución de las personas evaluadas en los 5 niveles de riesgo, por categoría.
3. **Dominios:** la misma distribución para los 10 dominios.
4. **Dimensiones:** intensidad relativa y prevalencia desfavorable en las 25 dimensiones.
5. **Individual:** calificación y nivel de riesgo de cada cuestionario, identificado por folio y sin datos personales.

Los filtros de Hospital (que aquí representa a las unidades ficticias), Año y Aplicación afectan a todas las páginas.

## Cómo abrirlo

1. Descarga o clona el repositorio en una carpeta local.
2. **Excel:** abre `PQ NOM 035.xlsx` desde esa misma carpeta. La ruta se calcula sola a partir de la ubicación del libro (hoja `CONFIG`, celda con el nombre `RUTA`).
3. **Power BI:** abre el archivo `.pbip`, ve a Transformar datos > Editar parámetros y cambia `RutaProyecto` por la ruta de tu carpeta, terminada en diagonal invertida (por ejemplo, `C:\NOM-035\`). Después presiona Actualizar.

## Vista del dashboard

![Inicio](Docs_img/01-inicio.jpg)
![Categorías](Docs_img/02-categorias.jpg)
![Dominios](Docs_img/03-dominios.jpg)
![Dimensiones](Docs_img/04-dimensiones.jpg)
![Individual](Docs_img/05-individual.jpg)

## Herramientas

Excel, Power Query (M), Power BI Desktop (proyecto PBIP) y DAX.

## Nota sobre los datos

Las respuestas se generaron para demostrar el modelo. No corresponden a personas ni a organizaciones reales, y los resultados no deben interpretarse como un diagnóstico.
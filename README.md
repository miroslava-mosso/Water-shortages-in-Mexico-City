# Water service reports in Mexico City

**Work in progress · JR Data Science Course Project · Miroslava Mosso Rojas**

How do citizen reports of water shortages vary across Mexico City's boroughs, and how might reporting rates relate to social development? This project uses public water-service records and the 2020 Social Development Index, with a focus on Iztapalapa. The [notebook](Reportes_de_agua_Miroslava.ipynb) is in Spanish.

**Current progress.** The notebook loads both datasets, checks missing values and duplicates, normalises borough names and explores report categories and dates. The borough comparison, rates per resident and analysis of their relationship with the index are still pending.

## Resumen en español

El proyecto explora si las tasas de reportes ciudadanos de falta de agua se relacionan con indicadores de desarrollo social de 2020 (es la base de datos más reciente que se encuentra disponible) y cómo se compara Iztapalapa con las demás alcaldías. La base de reportes abarca de enero de 2022 a principios de febrero de 2024. El periodo propuesto para la comparación es 2022–2023. Las tasas permitirán comparar la frecuencia de los reportes, que puede depender tanto de los problemas de suministro como del acceso a los canales de telecomunicación para reportarlos.

## Datos y ejecución

1. Descarga los archivos del Portal de Datos Abiertos de la CDMX. Crea una carpeta `data/` junto al notebook y guárdalos con estos nombres.

   | Fuente | Nombre local |
   | --- | --- |
   | [Reportes de incidentes de agua](https://www.datos.cdmx.gob.mx/dataset/reportes-de-agua/resource/a8069e94-c7cb-45d7-8166-561e80884422) | `Reportes_de_agua_cdmx.csv` o la exportación JSON de CKAN con `fields` y `records` como `Reportes_de_agua_cdmx.json` |
   | [Índice de Desarrollo Social 2020 por alcaldía](https://datos.cdmx.gob.mx/dataset/indice-de-desarrollo-social-de-la-ciudad-de-mexico-2020/resource/4a4c5668-1e7f-44d7-a448-6321f09074bf) | `indice_desarrollo_social_cdmx.csv` |
   | [Diccionario de IDS CDMX a nivel alcaldía](https://www.datos.cdmx.gob.mx/dataset/indice-de-desarrollo-social-de-la-ciudad-de-mexico-2020/resource/b72683c6-4557-4adb-911e-e6bbb41e54b7) | `diccionario_alcaldia.xlsx` |

2. Desde la carpeta del proyecto, instala las dependencias y abre JupyterLab.

   ```bash
   python3 -m pip install -r requirements.txt
   python3 -m jupyterlab
   ```

3. Abre `Reportes_de_agua_Miroslava.ipynb` y selecciona **Run → Run All Cells** para ver la exploración.

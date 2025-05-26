El desarrollo del trabajo se llevó a cabo en la plataforma Google Colab, donde se implementaron los pasos principales del flujo de análisis de datos: carga, limpieza, transformación, consulta y visualización. A continuación, se describen las etapas ejecutadas con detalle.
1.	Carga y lectura de los datasets
Se utilizó la librería Pandas para leer el archivo CSV (sales_data_sample.csv) y para consultar la base de datos SQLite (amazon.db). Esta última se generó a partir del archivo amazon.csv cargado previamente y convertido a base de datos mediante el uso de sqlite3.
 
2.	Análisis de valores faltantes
Se realizó un diagnóstico de valores nulos en ambos datasets. En el archivo sales_data_sample.csv, se observaron campos como STATE, TERRITORY y ADDRESSLINE2 con valores faltantes, los cuales se manejaron mediante filtrado o ignorando en el análisis. En el caso del dataset Amazon, no se presentaron valores nulos significativos.



3.	Transformación de datos
En el dataset Amazon, fue necesario limpiar las columnas actual_price y discounted_price, ya que contenían símbolos monetarios como ₹ y comas, que impedían el análisis numérico. Se usaron expresiones regulares para convertirlas a float.
En el dataset de ventas, se creó una nueva columna combinada PERIODO a partir de YEAR_ID y MONTH_ID para analizar tendencias mensuales.
4.	Consultas y agrupaciones

Se aplicaron operaciones de agrupación (groupby) para:

•	Calcular el total de ventas por línea de producto (PRODUCTLINE)

•	Totalizar ventas por país y por año

•	Evaluar ventas según el tamaño del trato (DEALSIZE)

En el dataset Amazon, también se identificaron las categorías de productos más frecuentes y los productos con mayor descuento.

Visualizaciones generadas

Dataset amazon.db

•	Top 10 categorías con más productos (barras con índice numérico + leyenda)

•	Relación entre precio real y con descuento (gráfico de dispersión)

•	Distribución de calificaciones (histograma)



Dataset sales_data_sample.csv
•	Ventas por línea de producto (gráfico interactivo con Bokeh)

•	Ventas por mes (barras interactivas con colores dinámicos)

•	Ventas por tamaño de trato (barras interactivas)

•	Distribución del precio sugerido (línea interactiva)




A lo largo de este trabajo académico se aplicaron herramientas fundamentales del análisis de datos utilizando Python, en el marco de un enfoque de Inteligencia Artificial aplicada. La implementación en Google Colab permitió una ejecución flexible y colaborativa, mientras que las librerías Pandas, Matplotlib y Bokeh ofrecieron un conjunto robusto de utilidades para limpiar, transformar y visualizar datos.
El uso de dos datasets provenientes de diferentes fuentes uno en formato CSV y otro convertido a base de datos SQLite permitió reforzar la capacidad de integrar datos estructurados y realizar análisis complementarios. A continuación, se presentan las principales conclusiones obtenidas a partir del análisis visual y estadístico:
Dataset Amazon (Base SQL)
1.	Distribución de categorías (Gráfico de barras indexado)
Se identificó una gran concentración de productos en pocas categorías, lo cual sugiere un sesgo comercial hacia ciertos segmentos. La categoría más repetida superó ampliamente a las demás, reflejando una política de catálogo centrada.
2.	Relación entre precio real y precio con descuento (Dispersión)
Se evidenció una correlación positiva clara: a mayor precio original, mayor precio con descuento. Sin embargo, también se detectaron productos de alto precio con descuentos significativos, lo que podría responder a estrategias promocionales agresivas.

3.	Distribución de calificaciones de productos (Histograma)
La mayoría de productos tienen calificaciones superiores a 4, lo que sugiere una percepción positiva general del catálogo. No obstante, también se observaron casos aislados con valoraciones bajas, útiles para análisis de calidad o reputación.
Dataset Ventas (CSV)
1.	Ventas por línea de producto (Barras interactivas)
“Classic Cars” es, por amplio margen, la línea con mayores ingresos, seguida por “Vintage Cars” y “Motorcycles”. Esto permite enfocar decisiones de inventario y marketing hacia las líneas más rentables.
2.	Tendencia de ventas mensual (Línea interactiva)
Se detectan picos de ventas recurrentes en noviembre y diciembre de cada año, lo cual sugiere una fuerte estacionalidad, posiblemente ligada a campañas navideñas o cierre de año fiscal.
3.	Ventas por tamaño de trato (Barras interactivas)
Los tratos de tamaño “Medium” representaron la mayor proporción de ingresos, seguidos por los de tipo “Small”. Esto indica que, aunque los tratos grandes son menos frecuentes, los tratos medianos son más constantes y rentables en volumen.
4.	Distribución de MSRP (Histograma)
La mayoría de productos tienen un precio sugerido entre $50 y $120, lo cual demuestra una estrategia de precios orientada al mercado medio. Esto sirve para establecer políticas de descuentos razonables sin comprometer el margen.
En conjunto, este análisis permitió aplicar herramientas clave del análisis de datos con fines exploratorios y descriptivos. Las visualizaciones generadas no solo cumplieron con su objetivo técnico, sino que también ofrecieron perspectivas accionables sobre el comportamiento comercial de productos y clientes. Esta experiencia fortalece las habilidades necesarias para liderar proyectos tecnológicos relacionados con inteligencia artificial y toma de decisiones basada en datos.





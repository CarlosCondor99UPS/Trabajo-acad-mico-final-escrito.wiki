
A lo largo de este trabajo académico se aplicaron herramientas fundamentales del análisis de datos utilizando Python, en el marco de un enfoque de Inteligencia Artificial aplicada. La implementación en Google Colab permitió una ejecución flexible y colaborativa, mientras que las librerías Pandas, Matplotlib y Bokeh ofrecieron un conjunto robusto de utilidades para limpiar, transformar y visualizar datos.
El uso de dos datasets provenientes de diferentes fuentes uno en formato CSV y otro convertido a base de datos SQLite permitió reforzar la capacidad de integrar datos estructurados y realizar análisis complementarios. A continuación, se presentan las principales conclusiones obtenidas a partir del análisis visual y estadístico:
Dataset Amazon (Base SQL)
1.	Distribución de categorías (Gráfico de barras indexado)
Se identificó una gran concentración de productos en pocas categorías, lo cual sugiere un sesgo comercial hacia ciertos segmentos. La categoría más repetida superó ampliamente a las demás, reflejando una política de catálogo centrada.

![image](https://github.com/user-attachments/assets/998e6959-2250-4503-b8ed-e2ae46d96e18)

2.	Relación entre precio real y precio con descuento (Dispersión)
Se evidenció una correlación positiva clara: a mayor precio original, mayor precio con descuento. Sin embargo, también se detectaron productos de alto precio con descuentos significativos, lo que podría responder a estrategias promocionales agresivas.

![image](https://github.com/user-attachments/assets/b1f1bc31-eb36-4a1e-9bd3-c926ab172fce)

3.	Distribución de calificaciones de productos (Histograma)
La mayoría de productos tienen calificaciones superiores a 4, lo que sugiere una percepción positiva general del catálogo. No obstante, también se observaron casos aislados con valoraciones bajas, útiles para análisis de calidad o reputación.

![image](https://github.com/user-attachments/assets/27ab7462-6c93-41b4-91fa-6ed7c661338f)


Dataset Ventas (CSV)

1.	Ventas por línea de producto (Barras interactivas)
“Classic Cars” es, por amplio margen, la línea con mayores ingresos, seguida por “Vintage Cars” y “Motorcycles”. Esto permite enfocar decisiones de inventario y marketing hacia las líneas más rentables.

![image](https://github.com/user-attachments/assets/8f963f3b-91bb-45bf-8010-340897668766)

2.	Tendencia de ventas mensual (Línea interactiva)
Se detectan picos de ventas recurrentes en noviembre y diciembre de cada año, lo cual sugiere una fuerte estacionalidad, posiblemente ligada a campañas navideñas o cierre de año fiscal.

![image](https://github.com/user-attachments/assets/07c495e8-184f-4706-a336-2492c6a7aca1)

3.	Ventas por tamaño de trato (Barras interactivas)
Los tratos de tamaño “Medium” representaron la mayor proporción de ingresos, seguidos por los de tipo “Small”. Esto indica que, aunque los tratos grandes son menos frecuentes, los tratos medianos son más constantes y rentables en volumen.

![image](https://github.com/user-attachments/assets/72366f87-aa97-4d66-bd37-1eeceb8e10b1)

4.	Distribución de MSRP (Histograma)
La mayoría de productos tienen un precio sugerido entre $50 y $120, lo cual demuestra una estrategia de precios orientada al mercado medio. Esto sirve para establecer políticas de descuentos razonables sin comprometer el margen.
En conjunto, este análisis permitió aplicar herramientas clave del análisis de datos con fines exploratorios y descriptivos. Las visualizaciones generadas no solo cumplieron con su objetivo técnico, sino que también ofrecieron perspectivas accionables sobre el comportamiento comercial de productos y clientes. Esta experiencia fortalece las habilidades necesarias para liderar proyectos tecnológicos relacionados con inteligencia artificial y toma de decisiones basada en datos.

![image](https://github.com/user-attachments/assets/0649fd26-14da-4849-a6e9-15520f129a2b)




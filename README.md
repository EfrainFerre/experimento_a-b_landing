# experimento_a-b_landing
📊 Objetivos del análisis
Evaluar si existen diferencias significativas en la tasa de conversión entre la Landing A y la Landing B.
Comparar el gasto promedio de los usuarios convertidos en cada landing.
Analizar la relación entre la fuente de tráfico y la conversión.
Analizar la relación entre el tipo de usuario (nuevo vs recurrente) y la conversión.
Generar recomendaciones para optimizar la estrategia de marketing.

🔎 Metodología
Se aplicaron pruebas chi-cuadrado de independencia para evaluar asociaciones entre variables categóricas (landing, traffic_source, user_type vs conversion).
Se aplicó una prueba t de dos muestras para comparar el gasto promedio entre las landings.
Se calcularon tasas de conversión (%) por categoría para interpretación de negocio.
Se realizaron visualizaciones con gráficos de barras para mostrar las diferencias.

📈 Resultados principales
Landing B genera mayor tasa de conversión (~15%) y mayor gasto promedio que Landing A (~13–14%).
Las fuentes de tráfico muestran tasas equilibradas (13.7–15%), con Email (14.99%) y Ads (14.74%) ligeramente por encima de Organic y Referral.
El tipo de usuario (nuevo vs recurrente) no presenta diferencias significativas (ambos ~14%).
Las pruebas estadísticas confirmaron que las diferencias entre landings y fuentes de tráfico son estadísticamente significativas, mientras que entre tipos de usuario no lo son.

💡Insights
Adoptar la Landing B como página principal, ya que convierte más y genera mayor gasto.
Potenciar campañas de Email y Ads, que muestran mejor desempeño en conversiones.
Mantener esfuerzos en Organic y Referral, dado que también aportan conversiones de manera estable.
No segmentar excesivamente por tipo de usuario, ya que no existen diferencias significativas en la conversión entre nuevos y recurrentes.
Replicar los elementos de diseño y contenido de la Landing B en futuras campañas para maximizar resultados.

🛠️ Tecnologías utilizadas
Python (pandas, scipy, matplotlib)
Jupyter Notebook para análisis exploratorio y pruebas estadísticas.


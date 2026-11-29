# Analisis-ConnectaTel
Análisis y limpieza de la bases de datos de ConnectaTel
📊 ConnectaTel – Análisis y segmentación de clientes
La empresa ConnectaTel de Mexico busca comprender los hábitos de consumo de sus clientes para identificar oportunidades comerciales y orientar sus estrategias de marketing.

🎯 Objetivo
Identificar los segmentos de clientes más frecuentes, comparar el consumo de llamadas y mensajes entre los planes Básico y Premium y detectar patrones de uso que apoyen decisiones de captación, retención y oferta de servicios.

📂 Datasets
Archivo	Contenido
plans.csv	Precios y beneficios de los planes.
users_latam.csv	Información demográfica y comercial de los clientes.
usage.csv	Registros de llamadas y mensajes.


🔎 Metodología
1. Carga y diagnóstico: revisión de estructura, tipos de datos, nulos y valores inválidos.
2. Limpieza y transformación: tratamiento de sentinels, fechas inconsistentes y métricas faltantes.
3. Consolidación de actividad por usuario mediante groupby()
4. Estadísticas descriptivas, histogramas y boxplots.
5. Detección de valores atípicos mediante el rango intercuartílico (IQR).
6. Segmentación por edad y nivel de uso, y análisis mediante tablas cruzadas.
📈 Hallazgos y recomendaciones
- Se identificaron 55 edades inválidas (1,375 %), 96 símbolos ? (2,4 %) y 40 fechas de registro fuera de rango (1 %). Los nulos de ciudad pasaron de 469 a 565 tras la limpieza.
- El 64,875 % de los clientes pertenece al plan Básico y el 35,125 % al Premium.
- Los adultos con uso medio constituyen el segmento más frecuente (37,5 % del total). Se propone evaluar campañas dirigidas a este grupo y estrategias de captación de jóvenes.
- Los límites superiores IQR de mensajes y llamadas son 11,50 y 10,50, respectivamente. Se recomienda estudiar los consumos elevados para identificar oportunidades de servicios adicionales, previa validación de los registros.
La efectividad de las campañas es una hipótesis que deberá comprobarse mediante pruebas e indicadores de conversión.
💻 Herramientas y ejecución
Herramientas: Python, Pandas, NumPy, Matplotlib, Seaborn y Jupyter Notebook.
1. Descarga el [notebook del proyecto](./ConnectaTel_sin_comentarios_revisora.ipynb) y los tres CSV originales.
2. Abre el notebook en Google Colab o Jupyter Notebook.
3. En un entorno local, instala las dependencias: pip install pandas numpy matplotlib seaborn notebook.
4. Carga los CSV y ajusta las rutas de pd.read_csv(). En Colab, sustituye /datasets/ por /content/ si subes los archivos a la carpeta predeterminada.
5. Reinicia el entorno y ejecuta todas las celdas en orden para reproducir las tablas, gráficos y resultados.

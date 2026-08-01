# sprint7-final-project
# Análisis de Comportamiento de Clientes — ConnectaTel

## 🎯 Objetivo del proyecto
Analizar el comportamiento de uso de clientes de ConnectaTel (empresa de 
telecomunicaciones en México y Colombia) a partir de datos de llamadas y 
mensajes, con el fin de identificar patrones de consumo, detectar valores 
atípicos y segmentar clientes para optimizar la oferta comercial.

## 📊 Datasets utilizados
- `plans.csv`: catálogo de planes (precio, minutos y GB incluidos, costos extra).
- `users_latam.csv`: información de clientes (edad, ciudad, fecha de registro, plan, churn).
- `usage.csv`: detalle de uso real (duración de llamadas, longitud de mensajes).

## 🛠️ Etapas del análisis
1. Carga y exploración inicial de los tres datasets.
2. Identificación de problemas de calidad (nulos, sentinels, fechas fuera de rango).
3. Limpieza de datos (corrección de sentinels y fechas imposibles).
4. Construcción de un perfil de uso por usuario (agregación de `usage`).
5. Estadística descriptiva y visualización de distribuciones y outliers.
6. Segmentación de clientes por edad y nivel de uso.
7. Conclusiones ejecutivas y recomendaciones comerciales.

## ▶️ Cómo ejecutar el notebook
1. Abrí el archivo `.ipynb` en [Google Colab](https://colab.research.google.com/) 
   o en Jupyter Notebook.
2. Asegurate de tener instaladas las librerías: `pandas`, `numpy`, `seaborn`, `matplotlib`.
3. Colocá los archivos `plans.csv`, `users_latam.csv` y `usage.csv` en la carpeta 
   `/datasets/` (o ajustá las rutas de `pd.read_csv()` según donde los tengas).
4. Ejecutá el notebook de principio a fin con `Kernel → Restart & Run All` 
   para asegurar reproducibilidad.

## 📁 Estructura del repositorio
├── notebooks/
│   └── ConnectaTel_Analysis.ipynb
├── datasets/
│   ├── plans.csv
│   ├── users_latam.csv
│   └── usage.csv
└── README.md

## 👤 Autor
[David Alejandro]

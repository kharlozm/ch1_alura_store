# Challenge: Alura Store:  Análisis de Datos

Bienvenidos al repositorio del Challenge 1 **Alura Store**. Este proyecto consiste en un análisis integral de datos de un comercio electrónico (e-commerce) con el objetivo de extraer *insights* de negocio, evaluar el rendimiento de múltiples sucursales.

## Descripción del Proyecto

Alura Store cuenta con 4 sucursales y una amplia base de clientes. En este proyecto se llevó a cabo un Análisis Exploratorio de Datos (EDA) profundo, uniendo bases de datos de clientes y transacciones de ventas del año 2023. Además, se desarrolló un análisis geoespacial el cual sirve para la toma de decisiones estratégicas (como la posible desinversión en sucursales menos rentables).

## Objetivos Principales
- **Exploración y Limpieza:** Analizar dataframes de clientes y ventas reales.
- **Métricas de Negocio:** Calcular ingresos totales, productos más/menos vendidos, ticket promedio y costos de envío por sucursal.
- **Visualización de Datos:** Creación de gráficos con Matplotlib y Seaborn para entender la distribución de categorías y el impacto logístico.
- **Análisis Geoespacial:** Mapeo de la concentración de ventas utilizando mapas de calor interactivos con Folium.

## Tecnologías y Librerías Utilizadas

El proyecto fue desarrollado en **Python** (entorno Google Colab) utilizando las siguientes librerías:

- `pandas` - Manipulación de datos.
- `matplotlib` y `seaborn` - Creación de visualizaciones estáticas e impactantes.
- `folium` - Generación de mapas de calor interactivos.

## Principales Hallazgos (Insights)
1. **Rendimiento Desigual:** La Tienda 1 lidera en ingresos, pero presenta los costos de envío más altos y la menor satisfacción del cliente.
2. **Impacto Logístico:** Existe una correlación directa entre el costo de envío elevado y las calificaciones bajas de los clientes.
3. **Decisión Estratégica:** A través de los datos, se fundamentó la recomendación de liquidar la Tienda 4 debido a su baja tracción.
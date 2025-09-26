Este proyecto es mi trabajo final del módulo  **Python for Data** . El objetivo era realizar un **análisis exploratorio de datos (EDA)** y crear un **dashboard** sencillo con los resultados. He escogido un conjunto de datos reales sobre vuelos y retrasos en EE. UU.

### Datos utilizados

* **airports.csv** : información básica de aeropuertos (códigos, localización).
* **flights.csv** : datos de vuelos con horas programadas, retrasos, cancelaciones y aerolíneas.
* **flights_enriched.csv** (generado por mí): dataset combinado y transformado con campos adicionales.
* **CSV resumidos para el dashboard** :
* `summary_kpis.csv`
* `summary_delay_by_airline.csv`
* `summary_delay_by_month.csv` (muestra Enero–Febrero)
* `summary_delay_by_hour.csv`

Debido al gran tamaño de los datos, trabajé con **muestras** representativas (aprox. 200.000 vuelos) para agilizar el análisis.

### Herramientas

* **Python + Pandas + NumPy** para la limpieza y análisis.
* **Visual Studio Code + Jupyter Notebook** para ejecutar el EDA.
* **Google Sheets** para crear el dashboard con KPIs y gráficos.

### Proceso seguido

1. **Carga de datos** : Importé los datos de aeropuertos y vuelos en Python.
2. **Limpieza básica** :

* Conversión de tipos numéricos.
* Eliminación de duplicados y espacios.
* Creación de variables binarias como `dep_delay_15` (retraso ≥15 minutos).

1. **Unión de datasets** : combiné vuelos con datos de aeropuertos para tener información geográfica.
2. **Análisis descriptivo** :

* % de retrasos ≥15 min.
* % de cancelaciones.
* Resúmenes por aerolínea, mes y hora de salida.

1. **Exportación de CSV resumidos** para poder cargar fácilmente en Google Sheets.
2. **Dashboard en Google Sheets** con KPIs y gráficos principales.

### Dashboard final

El dashboard muestra:

* **KPIs** (Total vuelos en muestra, % retraso ≥15 min., % cancelados).
* **% retraso ≥15 por aerolínea** (gráfico de barras).
* **% retraso ≥15 por mes** (gráfico de línea, muestra Jan–Feb).
* **% retraso ≥15 por hora de salida** (gráfico de barras).
* Capturas complementarias con:
  * % retraso por tramos de distancia.
  * Top aeropuertos de origen por % de retrasos.

Esto permite ver de un vistazo las aerolíneas más puntuales, los picos de retrasos por hora y la distribución según mes y distancia.

* Por limitaciones técnicas he usado **muestras parciales** (por ejemplo sólo Enero–Febrero en el gráfico por mes).

### Conclusiones

* La mayoría de aerolíneas tienen entre un 15 y 25 % de vuelos con retraso ≥15 minutos.
* Los retrasos son mayores en ciertas horas pico y varían por aerolínea y distancia.
* El dashboard, aunque sencillo, resume los indicadores clave de puntualidad y cancelaciones.

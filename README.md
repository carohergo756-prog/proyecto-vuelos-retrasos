# Proyecto 3: Vuelos y Retrasos

Análisis de vuelos domésticos en Estados Unidos mediante PySpark.

El objetivo es identificar patrones de retrasos por aeropuerto, estado de origen y horario.

## Datos

- **departure_delays.csv:** 1,391,578 registros de vuelos.
- **airport-codes-na.tsv:** catálogo de aeropuertos.

Fuente: https://github.com/josepgarcia/datos

## Requisitos

- Python
- Java
- PySpark
- Jupyter Notebook

## Ejecución

1. Clonar el repositorio y abrir su carpeta.
2. Activar un entorno con PySpark y Jupyter instalados.
3. Ejecutar `jupyter notebook`.
4. Abrir `Proyecto_Vuelos.ipynb` y ejecutar las celdas en orden.

Los datasets se descargan desde el propio notebook mediante wget.

## Actividades

- Carga y exploración de los datos.
- Join por código IATA y validación de registros.
- Clasificación de retrasos en cuatro niveles.
- Agregaciones por estado y ranking de rutas con Window Functions.
- Consulta SQL de la ruta con más vuelos.
- Bonus: comparación de retrasos por horario.

## Utilidad

El análisis permite identificar patrones de retrasos y apoyar la planificación operativa de aerolíneas y aeropuertos.

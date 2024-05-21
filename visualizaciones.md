# 🖼️ Descripción de las Visualizaciones Generadas

En esta sección se describe brevemente cada una de las visualizaciones generadas durante el proyecto. Estas visualizaciones ayudan a entender mejor los datos y los resultados obtenidos.

## Librería 1: Matplotlib

Descripción: Utilizando la librería Matplotlib, se generaron visualizaciones estáticas y de alta calidad. Matplotlib es una librería de Python ampliamente utilizada para crear gráficos bidimensionales en una variedad de formatos.

Instalación: Para instalar Matplotlib, usa el comando `pip install matplotlib`.

Importación de librerias: 
`import matplotlib.pyplot as plt`.

### Gráfica 1
Nombre: Gráfico de barras: Total de Accesos por Día de la Semana

Código:
```python
plt.figure(figsize=(10, 6))
df_mergue.groupby('created_at_day')['total_access_'].sum().plot(kind='bar')
plt.title('Total de Accesos por Día de la Semana')
plt.xlabel('Día de la Semana')
plt.ylabel('Total de Accesos')
plt.xticks(rotation=45)
plt.grid(True)
plt.show()
```

Visualización:

<img width="500" alt="l1_g1" src="https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/23688751/8c0cd884-56a7-4ae9-ab5d-9af46d26c700">



### Gráfica 2
Nombre: Gráfico de Barras: Minutos Totales de Interacción por Día

Código:

```python
grouped_df = df_mergue.groupby('created_at_day')['total_interaction_minutes'].sum().reset_index()
plt.figure(figsize=(10, 6))
plt.bar(grouped_df['created_at_day'], grouped_df['total_interaction_minutes'], color='skyblue')
plt.title('Minutos Totales de Interacción por Día')
plt.xlabel('Día de la Semana')
plt.ylabel('Minutos Totales de Interacción')
plt.xticks(rotation=45)
plt.grid(axis='y', linestyle='--', alpha=0.7)
plt.show()
```

Visualización:

<img width="500" alt="l1_g2" src="https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/23688751/a1c5bc6b-a06b-4ef5-bf14-b4cdc8a9f0d0">



## Librería 2: Bokeh

Descripción: Utilizando la librería Bokeh, se crearon visualizaciones interactivas que permiten una exploración más dinámica de los datos.

Instalación: Para instalar Matplotlib, usa el comando `pip install bokeh`.

Importación de librerias: 

```python
from bokeh.plotting import figure, show, output_notebook
from bokeh.models import ColumnDataSource
from bokeh.layouts import column
from bokeh.transform import factor_cmap
from bokeh.palettes import Spectral6
```


### Gráfica 1
Nombre:

Código:

Visualización:

### Gráfica 2
Nombre:

Código:

Visualización:

## Librería 3: Pywalker

Descripción: Utilizando la librería Pywalker, se exploraron los datos de manera interactiva. Pywalker proporciona una interfaz gráfica que permite generar visualizaciones y análisis de datos rápidamente

### Gráfica 1
Nombre:

Código:

Visualización:

### Gráfica 2
Nombre:

Código:

Visualización:

[Volver al Inicio](./Home)

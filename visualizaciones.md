# 🖼️ Descripción de las Visualizaciones Generadas

En esta sección se describe brevemente cada una de las visualizaciones generadas durante el proyecto. Estas visualizaciones ayudan a entender mejor los datos y los resultados obtenidos.

## Libreria 1: Seaborn

Descripción: Utilizandi la libreria Seaborn, se genero la visualizacion de valores nulos para validar ña calidad de los datos.

Instalación: Para instalar Matplotlib, utilizar el comando `pip install seaborn`.}

Importación de librerias: 
`import seaborn as sns`.

### Gráfica 1
Nombre: Gráfico de valores nulos del dataset.

<img width="500" alt="l1_g1" src="https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/16825761/726e51fc-7b57-465a-9948-43f23bc9d62e">

Código:
```python
sns.heatmap(datadb.isnull(), cbar=False)
plt.show()
```

## Librería 2: Matplotlib

Descripción: Utilizando la librería Matplotlib, se generaron visualizaciones estáticas y de alta calidad. Matplotlib es una librería de Python ampliamente utilizada para crear gráficos bidimensionales en una variedad de formatos.

Instalación: Para instalar Matplotlib, utilizar el comando `pip install matplotlib`.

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

<img width="600" alt="l1_g1" src="https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/23688751/8c0cd884-56a7-4ae9-ab5d-9af46d26c700">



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

<img width="600" alt="l1_g2" src="https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/23688751/a1c5bc6b-a06b-4ef5-bf14-b4cdc8a9f0d0">



## Librería 3: Bokeh

Descripción: Utilizando la librería Bokeh, se crearon visualizaciones interactivas que permiten una exploración más dinámica de los datos.

Instalación: Para instalar Matplotlib, utilizar el comando `pip install bokeh`.

Importación de librerias: 

```python
from bokeh.plotting import figure, show, output_notebook
from bokeh.models import ColumnDataSource
from bokeh.layouts import column
from bokeh.transform import factor_cmap
from bokeh.palettes import Spectral6
```

### Gráfica 1
Nombre: Total de accesos por Jornada

Código:

```python
output_notebook()
# Agrupar datos por `working_day`
grouped_df = df_mergue.groupby('working_day')['total_access_'].sum().reset_index()
source = ColumnDataSource(grouped_df)

# Lista de categorías de `working_day`
working_days = list(grouped_df['working_day'])
p = figure(x_range=working_days, title='Total de Accesos por Working Day', height=350, width=800)

# Crear gráfico de barras
p.vbar(x='working_day', top='total_access_', width=0.9, source=source, legend_field="working_day",
       line_color='white', fill_color=factor_cmap('working_day', palette=Spectral6, factors=working_days))

p.xgrid.grid_line_color = None
p.y_range.start = 0
p.xaxis.axis_label = 'Working Day'
p.yaxis.axis_label = 'Total de Accesos'
p.legend.orientation = "horizontal"
p.legend.location = "top_center"

show(p)
```

Visualización:

<img width="745" alt="l2_g1" src="https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/23688751/92b1cd42-83f1-4b47-81bc-c7f60d4e8ba4">


### Gráfica 2
Nombre: Total de accesos por Curso

Código:

```python
output_notebook()

# Agrupar datos por `name`
grouped_df = df_mergue.groupby('name')['total_access_'].sum().reset_index()

# Crear fuente de datos
source = ColumnDataSource(grouped_df)

# Lista de categorías de `name`
course_names = list(grouped_df['name'])
p = figure(x_range=course_names, title='Total de Accesos por Nombre del Curso', height=350, width=800, toolbar_location=None, tools="")

# Crear gráfico de barras
p.vbar(x='name', top='total_access_', width=0.9, source=source, legend_field="name",
       line_color='white', fill_color=factor_cmap('name', palette=Spectral6, factors=course_names))

p.xgrid.grid_line_color = None
p.y_range.start = 0
p.xaxis.axis_label = 'Nombre del Curso'
p.yaxis.axis_label = 'Total de Accesos'
p.xaxis.major_label_orientation = 0.8
p.legend.orientation = "horizontal"
p.legend.location = "top_center"

show(p)
```

Visualización:

<img width="653" alt="l2_g2" src="https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/23688751/9b329e70-1341-4ca3-9a69-16c5b14867b0">


## Librería 4: Pywalker

Descripción: Utilizando la librería Pywalker, se exploraron los datos de manera interactiva. Pywalker proporciona una interfaz gráfica que permite generar visualizaciones y análisis de datos rápidamente.


Instalación: Para instalar Pywalker, utilizar el comando `pip install pygwalker`.

Importación de librerias: 
`import pygwalker as pyg`.

Pywalker levanta una interfaz gráfica dentro del notebook en la que se puede configurar dinamicamente que columnas mostrar, asimismo varias posibles combinaciones para poder interpretar mejor los datos.
Para levantar la interfaz: `walker = pyg.walk(df_mergue)`.

Al ejecutar el comando nos mostrara una interfaz como esta

<img width="1080" alt="pywalker" src="https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/23688751/1d72e9f7-d445-47d9-bb00-bf3c69cc2820">


### Gráfica 1
Nombre: Total de minutos de interacción por jornada de cada curso

Visualización:

<img width="983" alt="l1_g3" src="https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/23688751/ddec8c27-69c5-43f5-a0d5-31e7dafeaa12">


### Gráfica 2
Nombre: Total de accesos por día de la semana agrupados por curso

Visualización:

<img width="997" alt="l3_g2" src="https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/23688751/44a4107c-e320-4651-add5-41deff4b7ea0">



[Volver al Inicio](./Home)

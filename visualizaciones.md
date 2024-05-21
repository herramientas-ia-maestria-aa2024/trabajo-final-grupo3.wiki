# 🖼️ Descripción de las Visualizaciones Generadas

En esta sección se describe brevemente cada una de las visualizaciones generadas durante el proyecto. Estas visualizaciones ayudan a entender mejor los datos y los resultados obtenidos.

## Librería 1: Matplotlib

Descripción: Utilizando la librería Matplotlib, se generaron visualizaciones estáticas y de alta calidad. Matplotlib es una librería de Python ampliamente utilizada para crear gráficos bidimensionales en una variedad de formatos.

Instalación: Para instalar Matplotlib, usa el comando `pip install matplotlib`.

Importación de `pip install matplotlib`.:
`import matplotlib.pyplot as plt`.

### Gráfica 1
Nombre:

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

### Gráfica 2
Nombre:

Código:

Visualización:

## Librería 2: Bokeh

Descripción: Utilizando la librería Bokeh, se crearon visualizaciones interactivas que permiten una exploración más dinámica de los datos.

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

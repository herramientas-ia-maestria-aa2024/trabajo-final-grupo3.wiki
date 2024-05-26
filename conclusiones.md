# 📝 Conclusiones

## 🏆 Resultados Obtenidos

Los principales resultados obtenidos fueron:
* Se recolectaron datos de accesos de usuarios y de cursos de la plataforma Canvas  de la modalidad abierta de la universidad Técnica Particular de Loja durante la semana del 8 al 14 de abril de 2024. La fuente de acceso de usuarios fue cargada directamente en el notebook de google colab, mientras que la fuente de información de cursos fue cargada en mongodb atlas

* Se realizó el análisis exploratorio de datos (EDA) para comprender las características y patrones de los datos. Durante este proceso se identificaron el volumen de información, variables y valores nulos, se eliminaron datos duplicados, se gestionaron valores nulos irrelevantes y se eliminaron columnas innecesarias.​

* La limpieza y transformación de datos permitió realizar estadísticas descriptivas para evaluar la calidad de los datos, la estandarización de formatos de fecha y hora para asegurar la consistencia, y la creación de cinco nuevas columnas (created_at_day, working_day, total_interaction_minutes, access_at) que permitieron un análisis más exhaustivo y global.​

* El uso de las librerías: Matplotlib, Bokeh y Pywalker permitieron presentar los resultados de forma gráfica, como:​

> * Total de accesos por día de la semana​
> * Minutos Totales de Interacción por día​
> * Total accesos por Jornada​
> * Total accesos por curso​
> * Total de minutos de interacción por jornada​
> * Total de accesos por día de la semana y curso​


## 💡 Lecciones Aprendidas

Durante el desarrollo del proyecto, se aprendieron las siguientes lecciones:

- Uso de herramientas colaborativas como GoogleColab
- Lectura de datasets en .csv directamente desde notebook
- Lectura de una base de datos(MongoDb) desde el notebook
- Análisis, limpieza y preparación de los datasets
- Combinación y agrupación de datasets
- Visualización de los resultados a través de gráficas con librerías Matplotlib, Bokeh, Pywalker


---

[Volver al Inicio](./Home)

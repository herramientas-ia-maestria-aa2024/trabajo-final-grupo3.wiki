# 🔧 Descripción de los Pasos Realizados en el Proyecto

Aquí se detalla cada paso seguido durante el desarrollo del proyecto, desde la recolección de datos hasta el análisis final.

## 🛠️ Paso 1: Recolección de Datos

En este primer paso, se recolectaron datos necesarios para el trabajo final. Estas fuentes de información o dataset indican el acceso de los usuarios en algunos cursos del LMS Canvas para el periodo Abr/2024-Ago/2024 de la Modalidad Abierta y a Distancia de Grado de la Universidad Técnica particular de Loja. Esta fuente de información reposa en la base de datos mongo que administra la Dirección General de Tecnología y Transformación Digital.

La recolección de datos incluyó dos fuentes de información:

1. **Accesos de Usuarios**: Se obtuvo registros de accesos de usuarios a diferentes cursos de la plataforma Canvas. La información es de desde el 08/04/2024 al 14/04/2024, que corresponde a la primera semana de abril, que incluye información sobre el tiempo de interacción, el tipo de solicitud, la URL visitada, entre otros.
   
2. **Cursos**: Se obtuvo registros de algunos cursos disponibles en la plataforma Canvas, incluyendo identificadores únicos, nombres de cursos, fechas de inicio y finalización, estado del curso, entre otros campo.

Estas dos fuentes de información se obtuvieron desde la base de datos mongo, la cual fueron exportadas a formato csv. La fuente de acceso fue cargada directamente en el notebook de google colab, mientras que la fuente de información de cursos fue cargada en mongodb atlas.

## 🛠️ Paso 2: Análisis Exploratorio de Datos (EDA)

El análisis exploratorio de datos (EDA) se realizó para comprender mejor las características y patrones dentro de los datos. Durante este paso, se llevaron a cabo las siguientes actividades:

1. **Análisis de datos**: Se identificó el volumen de información de cada dataset, las variables o columnas de cada fuente de información, además de valores nulos. Esta información fue graficada para entender los datos de manera visual.

1. **Eliminación de Datos Duplicados**: No se identificaron registros duplicados, debido a que la obtención de información se la realizó de registros únicos.
   
2. **Tratamiento de Valores Nulos**: Se conservaron valores nulos debido a que se encontraban en variables poco relevantes para tratamientos de los datos.
   
3. **Eliminación de datos**: Se realizó la eliminación de variables o columnas que no se consideran innecesarias para obtener el acceso de los usuarios a la plataforma Canvas, estos datos eliminados no daban contexto y se encontraban la mayor cantidad de valores vacíos.

## 🛠️ Paso 3: Limpieza y Transformación de Datos

La limpieza y transformación de datos es un paso crucial para asegurar la calidad y precisión del análisis de datos. Durante este paso, se realizaron las siguientes tareas:

1. **Estadísticas Descriptivas**: Se analizaron los datos en las variables numéricas y categóricas para conocer la calidad de los datos.

2. **Estandarización de Formatos**: Se aseguraron que todos los campos de fecha y hora estuvieran en un formato consistente para el tratamiento y análisis de la información.

3. **Creación de columnas**: Se crearon 5 columnas para poder obtener un análisis global del trabajo.

## 🖼️ Paso 4: Visualizaciones Generadas

Para comunicar los hallazgos y facilitar la interpretación de los datos, se generaron diversas visualizaciones, incluyendo:

1. **Gráficos de Barras**: Para mostrar la distribución de accesos de usuarios a lo largo del tiempo y entre diferentes contextos.
   


[Volver al Inicio](./Home)

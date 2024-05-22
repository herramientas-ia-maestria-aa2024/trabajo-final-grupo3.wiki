# 🔧 Descripción de los Pasos Realizados en el Proyecto

Aquí se detalla cada paso seguido durante el desarrollo del proyecto, desde la recolección de datos hasta el análisis final.

## 🛠️ Paso 1: Recolección de Datos

En este primer paso, se recolectaron datos necesarios para el trabajo final. Estas fuentes de información indican el acceso de los usuarios en algunos cursos del LMS Canvas para el periodo Abr/2024-Ago/2024 de la Modalidad Abierta y a Distancia de Grado de la Universidad Técnica particular de Loja. Esta fuente de información reposa en la base de datos mongo que administra la Dirección General de Tecnología y Transformación Digital.

La recolección de datos incluyó dos fuentes de información:

1. **Accesos de Usuarios**: Se obtuvo registros de accesos de usuarios a diferentes cursos de la plataforma Canvas. La información es de desde el 08/04/2024 al 14/04/2024, que corresponde a la primera semana de abril, que incluye información sobre el tiempo de interacción, el tipo de solicitud, la URL visitada, entre otros.
   
2. **Cursos**: Se obtuvo registros de algunos cursos disponibles en la plataforma Canvas, incluyendo identificadores únicos, nombres de cursos, fechas de inicio y finalización, estado del curso, entre otros campo.

Estas dos fuentes de información se obtuvieron desde la base de datos mongo, la cual fueron exportadas a formato csv. La fuente de acceso fue cargada directamente en el notebook de google colab, mientras que la fuente de información de cursos fue cargada en mongodb atlas.

## 🛠️ Paso 2: Análisis Exploratorio de Datos (EDA)

La limpieza de datos es un paso crucial para asegurar la calidad y precisión del análisis de estas datis. Durante este paso, se realizaron las siguientes tareas:

1. **Análisis de los datos**: Se identificaron y eliminaron registros duplicados para evitar redundancias.

1. **Eliminación de Datos Duplicados**: Se identificaron y eliminaron registros duplicados para evitar redundancias.
   
2. **Tratamiento de Valores Nulos**: Se manejaron los valores nulos mediante técnicas adecuadas, como la imputación con valores promedio o la eliminación de registros incompletos.
   
3. **Estandarización de Formatos**: Se aseguraron que todos los campos de fecha y hora estuvieran en un formato consistente. También se estandarizaron otros campos importantes, como identificadores y nombres.

## 🛠️ Paso 3: Limpieza y transformación de datos

El análisis exploratorio de datos (EDA) se realizó para comprender mejor las características y patrones dentro de los datos. Durante este paso, se llevaron a cabo las siguientes actividades:

1. **Estadísticas Descriptivas**: Se calcularon estadísticas descriptivas, como la media, mediana, desviación estándar, entre otros, para diferentes variables del dataset.
   
2. **Detección de Outliers**: Se identificaron y analizaron valores atípicos que podrían afectar el análisis.
   
3. **Análisis de Correlación**: Se realizaron análisis de correlación para identificar relaciones entre diferentes variables.

## 🖼️ Paso 4: Visualizaciones Generadas

Para comunicar los hallazgos y facilitar la interpretación de los datos, se generaron diversas visualizaciones, incluyendo:

1. **Gráficos de Barras**: Para mostrar la distribución de accesos de usuarios a lo largo del tiempo y entre diferentes contextos.
   


[Volver al Inicio](./Home)

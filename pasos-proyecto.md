# 🔧 Descripción de los Pasos Realizados en el Proyecto

Aquí se detalla cada paso seguido durante el desarrollo del proyecto, desde la recolección de datos hasta el análisis final.

## 🛠️ Paso 1: Recolección de Datos

En este primer paso, se recolectaron datos necesarios para el trabajo final. Estas fuentes de información o dataset indican el acceso de los usuarios en algunos cursos del LMS Canvas para el periodo Abr/2024-Ago/2024 de la Modalidad Abierta y a Distancia de Grado de la Universidad Técnica particular de Loja. Esta fuente de información reposa en la base de datos mongo que administra la Dirección General de Tecnología y Transformación Digital.

La recolección de datos incluyó dos fuentes de información:

1. **Accesos de Usuarios**: Se obtuvo registros de accesos de usuarios a diferentes cursos de la plataforma Canvas. La información es de desde el 08/04/2024 al 14/04/2024, que corresponde a la primera semana de abril, que incluye información sobre el tiempo de interacción, el tipo de solicitud, la URL visitada, entre otros.

Código:
```python
ruta = '/content/trabajo-final-grupo3/pages_views.csv'
df_page_view = pd.read_csv(ruta)
```
   
2. **Cursos**: Se obtuvo registros de algunos cursos disponibles en la plataforma Canvas, incluyendo identificadores únicos, nombres de cursos, fechas de inicio y finalización, estado del curso, entre otros campo.

Código:
```python
username = "herramientas"
password = "herramientas"
database = "herramientas"
mongo_url = f"mongodb+srv://{username}:{password}@herramientas.3wbmmdk.mongodb.net/?retryWrites=true&w=majority"

# Intentar conectar a MongoDB
try:
    client = MongoClient(
        mongo_url,
        tls=True,
        tlsAllowInvalidCertificates=True,
        connectTimeoutMS=30000,
        serverSelectionTimeoutMS=30000,
        socketTimeoutMS=30000
    )
    db = client[database]
    collection = db['courses']

    # Recupera los documentos de la colección
    documents = collection.find()

    # Convierte los documentos en una lista y luego en un DataFrame
    datadb = pd.DataFrame(list(documents))

    if documents:
       # Muestra un sample del DataFrame
      print(datadb.head())
    else:
        print("No se encontraron documentos que coincidan con el filtro.")
except Exception as e:
    print(f"Error al conectar a MongoDB: {e}")
```

Estas dos fuentes de información se obtuvieron desde la base de datos mongo, la cual fueron exportadas a formato csv. La fuente de acceso fue cargada directamente en el notebook de google colab, mientras que la fuente de información de cursos fue cargada en mongodb atlas.

## 🛠️ Paso 2: Análisis Exploratorio de Datos (EDA)

El análisis exploratorio de datos (EDA) se realizó para comprender mejor las características y patrones dentro de los datos. Durante este paso, se llevaron a cabo las siguientes actividades:

1. **Análisis de datos**: Se identificó el volumen de información de cada dataset, las variables o columnas de cada fuente de información, además de valores nulos. Esta información fue graficada para entender los datos de manera visual.

Datos faltantes en el dataset de Cursos:
Código:
```python
sns.heatmap(datadb.isnull(), cbar=False)
plt.show()
```
Visualización:

![image](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/70296131/e13d583e-64c3-4acc-8ccd-cfcb5016c0b1)


Datos faltantes en el dataset de Accesos de usaurios:
Código:
```python
df_page_view.missing.missing_value_heatmap ()
```
Visualización:

![image](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo3/assets/70296131/b3d4cac4-aac0-4fca-814e-c24d73cdc7b5)


1. **Eliminación de Datos Duplicados**: No se identificaron registros duplicados, debido a que la obtención de información se la realizó de registros únicos.
   
2. **Tratamiento de Valores Nulos**: Se conservaron valores nulos debido a que se encontraban en variables poco relevantes para tratamientos de los datos.
   
3. **Eliminación de datos**: Se realizó la eliminación de variables o columnas que no se consideran innecesarias para obtener el acceso de los usuarios a la plataforma Canvas, estos datos eliminados no daban contexto y se encontraban la mayor cantidad de valores vacíos.

## 🛠️ Paso 3: Limpieza y Transformación de Datos

La limpieza y transformación de datos es un paso crucial para asegurar la calidad y precisión del análisis de datos. Durante este paso, se realizaron las siguientes tareas:

1. **Estadísticas Descriptivas**: Se analizaron los datos en las variables numéricas y categóricas para conocer la calidad de los datos.

2. **Estandarización de Formatos**: Se aseguraron que todos los campos de fecha y hora estuvieran en un formato consistente para el tratamiento y análisis de la información.

3. **Creación de columnas**: Se crearon 5 columnas para poder obtener un análisis global del trabajo.

   


[Volver al Inicio](./Home)

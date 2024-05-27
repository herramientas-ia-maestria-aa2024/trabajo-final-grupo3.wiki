# 📊 Descripción del Dataset Usado

El proyecto se basa en dos conjuntos de datos principales: los accesos de usuarios y la información de los cursos en Canvas. A continuación, se presenta una descripción detallada de cada conjunto de datos, incluyendo la fuente, la estructura y las variables contenidas.

## 🗂️ Fuente del Dataset

El dataset fue obtenido de las siguientes fuentes:

1. **Accesos de Usuarios**: Información de los accesos de los usuarios a las diferentes páginas en la plataforma Canvas.
2. **Cursos en Canvas**: Información de los cursos disponibles en la plataforma Canvas.

## 📋 Estructura del Dataset

El dataset consta de las siguientes columnas para cada fuente de información:

##### Accesos de Usuarios

- **id**: UUID representando el acceso de vista de página. Es también el id único de la solicitud.
- **app_name**: Nombre de la aplicación que generó el acceso (si el acceso es a través de una API).
- **url**: URL solicitada.
- **context_type**: Tipo de contexto de la solicitud.
- **asset_type**: Tipo de recurso en el contexto de la solicitud.
- **controller**: Controlador de Rails que manejó la solicitud.
- **action**: Acción de Rails que manejó la solicitud.
- **interaction_seconds**: Aproximación del tiempo que el usuario pasó en la página, en segundos.
- **created_at**: Cuándo se hizo la solicitud.
- **user_request**: Indica si la solicitud fue iniciada por el usuario o automática (como una llamada AJAX).
- **render_time**: Tiempo que tomó renderizar la respuesta, en segundos.
- **user_agent**: User-agent del navegador o programa que hizo la solicitud.
- **participated**: Verdadero si la solicitud cuenta como participación (ej., enviar tareas).
- **http_method**: Método HTTP como GET o POST.
- **remote_ip**: Dirección IP de origen de la solicitud.
- **links**: Enlaces de la vista de página para definir las relaciones (usuario, cuenta).

##### Cursos en Canvas

- **id**: Identificador único del curso.
- **sis_course_id**: Identificador SIS del curso (si está definido).
- **uuid**: UUID del curso.
- **integration_id**: Identificador de integración del curso (si está definido).
- **sis_import_id**: Identificador único para la importación SIS.
- **name**: Nombre completo del curso.
- **course_code**: Código del curso.
- **original_name**: Nombre real del curso.
- **workflow_state**: Estado actual del curso (uno de 'unpublished', 'available', 'completed', o 'deleted').
- **account_id**: Cuenta asociada con el curso.
- **root_account_id**: Cuenta raíz asociada con el curso.
- **enrollment_term_id**: Término de inscripción asociado con el curso.
- **created_at**: Fecha de creación del curso.
- **start_at**: Fecha de inicio del curso.
- **end_at**: Fecha de fin del curso.
- **locale**: Configuración regional del curso.
- **enrollments**: Lista de inscripciones que vinculan al usuario actual con el curso.
- **total_students**: Número total de estudiantes activos e invitados en el curso.
- **calendar**: Calendario del curso.
- **term**: Objeto de término de inscripción para el curso.


## 📊 Variables del Dataset

- **id**: Identificador único del registro o recurso.
- **context_type**: Tipo de contexto para la solicitud o recurso.
- **created_at**: Fecha y hora de creación del registro o recurso.
- **user_agent**: Información del agente de usuario que realizó la solicitud.
- **interaction_seconds**: Tiempo de interacción en segundos.
- **http_method**: Método HTTP utilizado en la solicitud.
- **remote_ip**: Dirección IP del origen de la solicitud.
- **course_code**: Código del curso.
- **name**: Nombre del curso o recurso.
- **start_at**: Fecha y hora de inicio del curso o recurso.
- **end_at**: Fecha y hora de finalización del curso o recurso.

---

[Volver al Inicio](./Home)

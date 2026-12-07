# API de Gestión de Tareas

API REST desarrollada con Django y Django REST Framework para la gestión de tareas y usuarios.

## Tecnologías

- Python 3.13
- Django 5.x
- Django REST Framework
- drf-spectacular (documentación Swagger)

## Instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/gofesu6-asturias/Practica-creacion-APP.git
cd Practica-creacion-APP

# 2. Crear entorno virtual
python -m venv venv
venv\Scripts\activate # En Windows
source venv/bin/activate # En Mac / Linux

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Migraciones
python manage.py makemigrations
python manage.py migrate

# 5. Crear superusuario (opcional, para el admin)
python manage.py createsuperuser

# 6. Arrancar el servidor
python manage.py runserver
La API estará en `http://127.0.0.1:8000/api/`

Documentación

Documentación interactiva con Swagger, se puede probar la API desde el navegador sin usar Postman:

- Swagger UI: `http://127.0.0.1:8000/api/docs/`
- Esquema OpenAPI: `http://127.0.0.1:8000/api/schema/`
- Panel de administración: `http://127.0.0.1:8000/admin/`

Endpoints

Tasks
Método Endpoint Descripción
GET `/api/tasks/` Listar todas las tareas
POST `/api/tasks/` Crear una tarea
GET `/api/tasks/<id>/` Ver una tarea
PUT / PATCH `/api/tasks/<id>/` Actualizar una tarea
DELETE `/api/tasks/<id>/` Borrar una tarea (devuelve 204 No Content)
*Ejemplo de creación de tarea:*
{
  "title": "Estudiar Django",
  "description": "Repasar vistas genéricas",
  "completed": false,
  "user": 1
}
Users
Método Endpoint Descripción
GET `/api/users/` Listar todos los usuarios
POST `/api/users/` Crear un usuario
GET `/api/users/<id>/` Ver un usuario y sus tareas
PUT / PATCH `/api/users/<id>/` Actualizar un usuario
DELETE `/api/users/<id>/` Borrar un usuario
*Ejemplo de creación de usuario:*
{
  "username": "ana",
  "email": "ana@ejemplo.com",
  "first_name": "Ana",
  "last_name": "García",
  "password": "12345678"
}
La contraseña se envía al crear, pero nunca se devuelve en un GET (`write_only`). Se guarda encriptada con `create_user` / `set_password`.

Modelos

Task
- `title`: CharField, título de la tarea
- `description`: TextField, descripción
- `completed`: BooleanField, por defecto `False`
- `created_at`: DateTimeField, auto_now_add
- `user`: ForeignKey a `User`, con `related_name='tasks'`, `on_delete=CASCADE`

Si se borra un usuario, se borran en cascada sus tareas.

User
Se usa el `User` de `django.contrib.auth.models`, no se crea un modelo propio.

Estructura del proyecto
projectname/
├── myapp/
│ ├── models.py # Task + relación con User
│ ├── serializers.py # TaskSerializer, UserSerializer
│ ├── views.py # Vistas genéricas CRUD
│ └── urls.py # Rutas /tasks/ y /users/
├── projectname/
│ ├── settings.py
│ └── urls.py # Incluye /api/ + /api/docs/
└── README.md
Decisiones de diseño

- *Vistas genéricas:* Se usan `ListCreateAPIView` y `RetrieveUpdateDestroyAPIView` para no duplicar código. Una sola clase `TaskDetailView` cubre GET, PUT, PATCH y DELETE sobre `/tasks/<id>/`.
- *Sin rutas verbales:* No existen rutas como `/tasks/update/` o `/tasks/delete/`. En REST la URL es el recurso y el verbo HTTP indica la acción.
- *DELETE devuelve 204:* Al borrar no se devuelve cuerpo, solo código `204 No Content`, que es el estándar.
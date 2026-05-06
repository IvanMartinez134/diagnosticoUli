# ADT - Administrador de Tareas

Descripción
-----------

Proyecto simple de administración de tareas creado con Django. Permite crear, editar, marcar como completadas y eliminar tareas. Cada tarea tiene un título, una descripción y una fecha final de entrega.

Tecnologías utilizadas
----------------------

- Python 3.12+
- Django 5.2.14
- SQLite (base de datos por defecto)
- Bootstrap 5 (para estilos en los templates)

Funcionalidades
---------------

- Crear una tarea con título, descripción y fecha de entrega.
- Listar tareas registradas.
- Marcar/Desmarcar tarea como finalizada (toggle).
- Editar tarea existente.
- Eliminar tarea (confirmación previa).
- Interfaz web simple con Bootstrap.

Estructura relevante
--------------------

- `ADT/` — proyecto Django principal.
- `ADT/tasks/` — app de tareas con modelos, vistas, formularios y templates.
	- `models.py`: contiene la entidad `Task`.
	- `views.py`: vistas para listado, crear, editar, eliminar y toggle.
	- `templates/tasks/`: `task_list.html`, `task_form.html`, `confirm_delete.html`.

Instrucciones para ejecutar el proyecto
--------------------------------------

1. Clona o descarga este repositorio y sitúate en la raíz del proyecto.

2. (Opcional pero recomendado) Crea y activa un entorno virtual:

```bash
python -m venv venv
# Windows PowerShell
.\venv\Scripts\Activate.ps1
# Windows cmd
.\venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

3. Instala Django:

```bash
pip install django==5.2.14
```

4. Ejecuta migraciones y crea la base de datos:

```bash
python ADT/manage.py makemigrations
python ADT/manage.py migrate
```

5. Inicia el servidor de desarrollo:

```bash
python ADT/manage.py runserver
```

6. Abre en el navegador: http://127.0.0.1:8000/ para ver la lista de tareas.

Evidencias / Capturas de pantalla
--------------------------------

Agrega tus capturas dentro de una carpeta `docs/screenshots/` y enlázalas aquí. Ejemplo de cómo incluir una imagen en este README:

```markdown
![Lista de tareas](docs/screenshots/task_list.png)
![Formulario crear tarea](docs/screenshots/task_form.png)
```

Indica en la carpeta `docs/screenshots/` al menos:
- `task_list.png` — vista de la lista de tareas.
- `task_form.png` — formulario de creación/edición.
- `task_delete.png` — confirmación de borrado (opcional).

Uso de IA
---------

Se utilizó asistencia de IA (ChatGPT/GitHub Copilot) para generar y acelerar la implementación del CRUD, la estructura de la app y los templates. La IA ayudó a crear el modelo `Task`, las vistas y los templates, y a preparar este `README.md`.


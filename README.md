# Mi-portafolio-Version-2
El portafolio

¡Excelente iniciativa! Aquí tienes una guía completa y detallada, paso a paso, para crear un portafolio personal con Python y Django, diseñada especialmente para estudiantes de nivel principiante.

---

### **Objetivo: Crear un Portafolio Personal con Django**

Vamos a construir un sitio web de portafolio simple pero profesional que mostrará tu información, proyectos y experiencia. No usaremos una base de datos para la información principal, sino que la definiremos directamente en nuestras vistas, lo cual es ideal para empezar.

### **Paso 0: Estructura Final del Proyecto**

Antes de empezar, es útil visualizar cómo quedará organizada nuestra carpeta de trabajo. Al final, tendrás algo así:

```
Mi_Portafolio/
├── backend_portafolio/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── app_portafolio/
│   ├── migrations/
│   │   └── __init__.py
│   ├── static/
│   │   ├── css/
│   │   │   └── styles.css
│   │   └── images/
│   │       ├── (aquí irán tus imágenes: avatar.png, crud.png, etc.)
│   ├── templates/
│   │   ├── acerca_de_mi.html
│   │   ├── base.html
│   │   ├── certificados.html
│   │   ├── contacto.html
│   │   ├── experiencia_laboral.html
│   │   ├── footer.html
│   │   ├── inicio.html
│   │   ├── navbar.html
│   │   └── proyectos.html
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
│
├── venv/ (nuestro entorno virtual)
└── manage.py
```

---

### **Paso 1: Preparación del Entorno (Windows)**

#### 1.1. Acceder a la Terminal de Windows
*   Presiona la tecla **Windows** + **R**.
*   En la ventana que aparece, escribe `cmd` y presiona **Enter**. Se abrirá la consola de comandos.

#### 1.2. Crear la Carpeta de Trabajo
En la terminal, vamos a crear la carpeta principal en el Escritorio (puedes elegir otra ubicación si lo prefieres).

```bash
# Ir al Escritorio
cd Desktop

# Crear la carpeta del proyecto
mkdir Mi_Portafolio

# Entrar a la nueva carpeta
cd Mi_Portafolio
```

#### 1.3. Abrir Visual Studio Code desde la Terminal
Asegúrate de tener Visual Studio Code instalado y que la opción "Agregar a PATH" estuviera seleccionada durante la instalación.

```bash
# Estando dentro de la carpeta Mi_Portafolio, ejecuta:
code .
```
Este comando (`code .`) abre VS Code en la carpeta actual.

#### 1.4. Verificar la Instalación de Python
Dentro de la terminal de VS Code (**Terminal -> New Terminal**), verifica que Python esté instalado.

```bash
python --version
# o también
py --version
```
Deberías ver una versión de Python 3.x.x.

#### 1.5. Crear un Entorno Virtual
Un entorno virtual es una carpeta que contiene una instalación de Python aislada. Es una práctica fundamental para no mezclar las dependencias de diferentes proyectos.

```bash
# Comando para crear el entorno virtual llamado 'venv'
py -m venv venv
```
Verás que se crea una nueva carpeta `venv` en tu proyecto.

#### 1.6. Activar el Entorno Virtual
Para poder usarlo, necesitas activarlo.

```bash
# Comando de activación en Windows CMD
.\venv\Scripts\activate
```
Cuando esté activo, verás `(venv)` al inicio de la línea de comandos. **¡Siempre trabaja con el entorno virtual activo!**

#### 1.7. Seleccionar el Intérprete de Python en VS Code
1.  Presiona **Ctrl + Shift + P** para abrir la paleta de comandos.
2.  Escribe `Python: Select Interpreter`.
3.  Selecciona la opción que tenga `('venv': venv)` en su descripción. Esto le dice a VS Code que use el Python de tu entorno virtual.

---

### **Paso 2: Instalación y Creación del Proyecto Django**

#### 2.1. Instalar Django
Con el entorno virtual activo, instala Django usando `pip`.

```bash
pip install django
```

#### 2.2. Crear el Proyecto Django
Vamos a crear el proyecto de manera que no genere una carpeta extra innecesaria.

```bash
# El punto '.' al final es muy importante.
# Le dice a Django que cree el proyecto en la carpeta actual (Mi_Portafolio).
django-admin startproject backend_portafolio .
```
Ahora verás los archivos de configuración de Django (`manage.py`, etc.) directamente en `Mi_Portafolio`.

#### 2.3. Ejecutar el Servidor por Primera Vez
Verifiquemos que todo funciona hasta ahora.

```bash
python manage.py runserver
```
Abre tu navegador web y ve a `http://127.0.0.1:8000/`. Deberías ver la página de bienvenida de Django. Presiona **Ctrl + C** en la terminal para detener el servidor.

---

### **Paso 3: Creación de la Aplicación y Migraciones**

#### 3.1. Crear la Aplicación "app_portafolio"
Un proyecto Django se compone de una o más "aplicaciones". Crearemos una para nuestro portafolio.

```bash
python manage.py startapp app_portafolio
```
Se creará una nueva carpeta `app_portafolio` con sus propios archivos.

#### 3.2. Usar `makemigrations` y `migrate`
Aunque no vamos a crear nuestros propios modelos en `models.py`, Django tiene modelos internos (para usuarios, sesiones, etc.). Necesitamos crear las tablas correspondientes en la base de datos (por defecto, un archivo `db.sqlite3`).

```bash
# Prepara las migraciones para los modelos internos de Django
python manage.py makemigrations

# Aplica esas migraciones para crear las tablas en la base de datos
python manage.py migrate
```

---

### **Paso 4: Configuración del Proyecto y la Aplicación**

#### 4.1. Configurar `settings.py`
Abre el archivo `backend_portafolio/settings.py` y realiza dos cambios:

1.  **Registra tu nueva aplicación:** Busca la lista `INSTALLED_APPS` y añade `'app_portafolio'` al final.

    ```python
    # backend_portafolio/settings.py

    INSTALLED_APPS = [
        'django.contrib.admin',
        'django.contrib.auth',
        'django.contrib.contenttypes',
        'django.contrib.sessions',
        'django.contrib.messages',
        'django.contrib.staticfiles',
        'app_portafolio',  # <--- AÑADIR ESTA LÍNEA
    ]
    ```
2.  **Configura los archivos estáticos (CSS, imágenes):** Al final del archivo, añade esta línea para que Django sepa dónde buscar los archivos estáticos a nivel de proyecto.

    ```python
    # backend_portafolio/settings.py

    # ... al final del archivo
    STATICFILES_DIRS = [BASE_DIR / 'static']
    ```

#### 4.2. Configurar `urls.py` del Proyecto
Abre `backend_portafolio/urls.py`. Vamos a decirle que todas las rutas (`''`) sean manejadas por nuestra `app_portafolio`.

```python
# backend_portafolio/urls.py

from django.contrib import admin
from django.urls import path, include  # <-- Asegúrate de importar 'include'

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('app_portafolio.urls')),  # <-- AÑADIR ESTA LÍNEA
]
```

---

### **Paso 5: Lógica de la Aplicación (`app_portafolio`)**

#### 5.1. Crear `urls.py` en `app_portafolio`
Dentro de la carpeta `app_portafolio`, crea un nuevo archivo llamado `urls.py`. Este archivo manejará las rutas específicas de nuestra aplicación.

*   **Código para `app_portafolio/urls.py`:**

```python
# app_portafolio/urls.py

from django.urls import path
from . import views

urlpatterns = [
    path('', views.inicio, name='inicio'),
    path('acerca_de_mi/', views.acerca_de_mi, name='acerca_de_mi'),
    path('proyectos/', views.proyectos, name='proyectos'),
    path('experiencia/', views.experiencia_laboral, name='experiencia_laboral'),
    path('certificados/', views.certificados, name='certificados'),
    path('contacto/', views.contacto, name='contacto'),
]
```

#### 5.2. Escribir las Vistas en `views.py`
Abre `app_portafolio/views.py`. Aquí definimos qué contenido se mostrará para cada URL.

*   **Código para `app_portafolio/views.py`:**

```python
# app_portafolio/views.py

from django.shortcuts import render

# Create your views here.
def inicio(request):
    return render(request, 'inicio.html')

def acerca_de_mi(request):
    return render(request, 'acerca_de_mi.html')

def proyectos(request):
    mis_proyectos = [
        {'titulo':'Crud postres con foto en Django',
         'ruta_imagen':'images/crud-postres.png',}, # Se cambió 'ruta_imgen' por 'ruta_imagen' para consistencia
        {'titulo':'Crud de Alumnos con Django',
         'ruta_imagen':'images/crud-alumnos.png',},
        {'titulo':'Gestor de ordenes con Django',
         'ruta_imagen':'images/gestor-ordenes.png',},
    ]
    context = {'proyectos': mis_proyectos}
    return render(request, 'proyectos.html', context)

def experiencia_laboral(request):
    experiencia = [
        {'institucion': 'Cbtis 128', # Se cambió 'preparatoria' por 'institucion' para ser más genérico
         'puesto': 'Programacion',  # Se cambió 'carrera' por 'puesto'
         'fecha_inicio': '2020',
         'fecha_fin': '2023'},
        {'institucion': 'Conalep I Juarez',
         'puesto': 'Informatica',
         'fecha_inicio': '2018',
         'fecha_fin': '2020'},
    ]
    context = {'experiencia': experiencia}
    return render(request, 'experiencia_laboral.html', context)

# Vistas adicionales para que las URLs funcionen sin errores
def certificados(request):
    # Aquí podrías agregar lógica para certificados si quisieras en el futuro
    return render(request, 'certificados.html')

def contacto(request):
    # Aquí podrías agregar lógica para contacto si quisieras en el futuro
    return render(request, 'contacto.html')
```

---

### **Paso 6: Creación de Carpetas para Frontend**

Sigue esta estructura dentro de `app_portafolio`:

1.  **Crear carpeta `templates`:** Dentro de `app_portafolio`, crea una carpeta llamada `templates`.
2.  **Crear carpeta `static`:** Dentro de `app_portafolio`, crea otra carpeta llamada `static`.
3.  **Dentro de `static`:** Crea dos carpetas: `css` e `images`.
4.  **Dentro de `css`:** Crea un archivo llamado `styles.css`.
5.  **Dentro de `templates`:** Crea todos los archivos `.html` solicitados (`base.html`, `inicio.html`, etc.).

**IMPORTANTE:** Consigue las imágenes que necesites y guárdalas en `app_portafolio/static/images/`. Por ejemplo:
*   `avatar.png` (tu foto)
*   `html.png`, `css.png`, `js.png`, `python.png`, `react.png`, `django.png` (logos de tecnologías)
*   `linkedin.png`, `github.png`, `youtube.png` (íconos de redes sociales)
*   `crud-postres.png`, `crud-alumnos.png`, `gestor-ordenes.png` (capturas de tus proyectos)

---

### **Paso 7: Código de las Plantillas HTML**

#### 7.1. `styles.css` (Colores y Estilos)
*   **Ruta:** `app_portafolio/static/css/styles.css`

```css
/* app_portafolio/static/css/styles.css */

/* Paleta de colores suaves y modernos */
:root {
    --color-primario: #2c3e50;    /* Azul oscuro */
    --color-secundario: #3498db; /* Azul claro */
    --color-fondo: #ecf0f1;      /* Gris muy claro */
    --color-texto: #34495e;      /* Gris oscuro */
    --color-blanco: #ffffff;
    --color-acento: #e74c3c;     /* Rojo suave */
}

body {
    background-color: var(--color-fondo);
    color: var(--color-texto);
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.navbar-custom {
    background-color: var(--color-primario);
    box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
}

.navbar-custom .navbar-brand,
.navbar-custom .nav-link {
    color: var(--color-blanco);
}

.navbar-custom .nav-link:hover {
    color: var(--color-secundario);
}

.jumbotron-custom {
    background-color: var(--color-blanco);
    border-radius: 15px;
    padding: 2rem;
}

.avatar {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    border: 5px solid var(--color-secundario);
    object-fit: cover;
}

.social-icon {
    width: 40px;
    height: 40px;
    margin: 0 10px;
    transition: transform 0.2s;
}

.social-icon:hover {
    transform: scale(1.2);
}

.tech-icon {
    transition: transform 0.2s;
}

.tech-icon:hover {
    transform: translateY(-5px);
}

.card {
    border: none;
    border-radius: 15px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
    transform: translateY(-10px);
    box-shadow: 0 12px 24px rgba(0,0,0,0.15);
}

.card-title {
    color: var(--color-primario);
    font-weight: bold;
}

.btn-custom {
    background-color: var(--color-secundario);
    color: var(--color-blanco);
    border: none;
    border-radius: 20px;
    padding: 10px 25px;
}

.btn-custom:hover {
    background-color: #2980b9; /* Un azul un poco más oscuro */
    color: var(--color-blanco);
}

footer {
    background-color: var(--color-primario);
    color: var(--color-fondo);
}
```

#### 7.2. `base.html` (La Plantilla Maestra)
*   **Ruta:** `app_portafolio/templates/base.html`

```html
{% load static %}
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}Mi Portafolio{% endblock %}</title>
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- CSS Personalizado -->
    <link rel="stylesheet" href="{% static 'css/styles.css' %}">
</head>
<body class="d-flex flex-column min-vh-100">

    {% include 'navbar.html' %}

    <main class="container my-5 flex-grow-1">
        {% block content %}
        <!-- El contenido de cada página irá aquí -->
        {% endblock %}
    </main>

    {% include 'footer.html' %}
    
    <!-- Bootstrap JS Bundle -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

#### 7.3. `navbar.html` (Barra de Navegación)
*   **Ruta:** `app_portafolio/templates/navbar.html`

```html
<nav class="navbar navbar-expand-lg navbar-dark navbar-custom">
    <div class="container-fluid">
      <a class="navbar-brand fw-bold" href="{% url 'inicio' %}">Profe Nava</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item">
            <a class="nav-link" href="{% url 'inicio' %}">Inicio</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="{% url 'acerca_de_mi' %}">Acerca de...</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="{% url 'proyectos' %}">Proyectos</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="{% url 'experiencia_laboral' %}">Experiencia</a>
          </li>
        </ul>
      </div>
    </div>
</nav>
```

#### 7.4. `footer.html` (Pie de Página)
*   **Ruta:** `app_portafolio/templates/footer.html`

```html
<footer class="footer mt-auto py-3 text-center">
    <div class="container">
      <span>&copy; {% now "Y" %} Derechos Reservados | Elaborado por Ing. Eliseo Nava</span>
    </div>
</footer>
```

#### 7.5. `inicio.html` (Página Principal)
*   **Ruta:** `app_portafolio/templates/inicio.html`

```html
{% extends 'base.html' %}
{% load static %}

{% block title %}Inicio | Eliseo Nava{% endblock %}

{% block content %}
<div class="container text-center">
    <div class="row">
        <div class="col-md-8 mx-auto jumbotron-custom">
            <img src="{% static 'images/avatar.png' %}" alt="Avatar de Eliseo Nava" class="avatar mb-4">
            
            <p class="lead">Hola, mi nombre es</p>
            <h1 class="display-3 fw-bold">Eliseo Nava</h1>
            <h2 class="text-muted">Yo soy Youtuber y Desarrollador</h2>
            
            <div class="mt-4">
                <a href="#"><img src="{% static 'images/linkedin.png' %}" alt="LinkedIn" class="social-icon"></a>
                <a href="#"><img src="{% static 'images/github.png' %}" alt="GitHub" class="social-icon"></a>
                <a href="#"><img src="{% static 'images/youtube.png' %}" alt="YouTube" class="social-icon"></a>
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

#### 7.6. `acerca_de_mi.html`
*   **Ruta:** `app_portafolio/templates/acerca_de_mi.html`

```html
{% extends 'base.html' %}
{% load static %}

{% block title %}Acerca de mí{% endblock %}

{% block content %}
<div class="container">
    <div class="row align-items-center">
        <div class="col-md-4 text-center">
            <img src="{% static 'images/avatar.png' %}" alt="Foto de Eliseo Nava" class="avatar">
        </div>
        <div class="col-md-8">
            <h1 class="display-4">Hola !</h1>
            <p class="lead">
                Aporto una trayectoria diversa que abarca roles como formador de Django Full Stack, profesor de programación. Además, cuento con experiencia en la academia de Programación.
            </p>
            <p>
                Como instructor full stack de Python, me dedico a ayudar a otros a aprender Python y Django, a la vez que mejoro continuamente mis habilidades de programación. Tengo una sólida base en Python y un profundo conocimiento de sus conceptos, sintaxis y mejores prácticas.
            </p>
        </div>
    </div>

    <hr class="my-5">

    <div class="text-center">
        <h2 class="mb-4">Mi Pila Tecnológica</h2>
        <div class="d-flex justify-content-center flex-wrap">
            <img src="{% static 'images/html.png' %}" alt="HTML" width="70" height="70" class="m-3 tech-icon">
            <img src="{% static 'images/css.png' %}" alt="CSS" width="70" height="70" class="m-3 tech-icon">
            <img src="{% static 'images/js.png' %}" alt="JavaScript" width="70" height="70" class="m-3 tech-icon">
            <img src="{% static 'images/python.png' %}" alt="Python" width="70" height="70" class="m-3 tech-icon">
            <img src="{% static 'images/django.png' %}" alt="Django" width="70" height="70" class="m-3 tech-icon">
            <img src="{% static 'images/react.png' %}" alt="React" width="70" height="70" class="m-3 tech-icon">
        </div>
    </div>
</div>
{% endblock %}
```

#### 7.7. `proyectos.html`
*   **Ruta:** `app_portafolio/templates/proyectos.html`

```html
{% extends 'base.html' %}
{% load static %}

{% block title %}Mis Proyectos{% endblock %}

{% block content %}
<div class="container">
    <h1 class="text-center mb-5">Mis Proyectos</h1>
    <div class="row g-4">
        {% for proyecto in proyectos %}
        <div class="col-md-4">
            <div class="card h-100">
                <img src="{% static proyecto.ruta_imagen %}" class="card-img-top" alt="{{ proyecto.titulo }}">
                <div class="card-body">
                    <h5 class="card-title">{{ proyecto.titulo }}</h5>
                </div>
            </div>
        </div>
        {% endfor %}
    </div>
</div>
{% endblock %}
```

#### 7.8. `experiencia_laboral.html`
*   **Ruta:** `app_portafolio/templates/experiencia_laboral.html`

```html
{% extends 'base.html' %}
{% load static %}

{% block title %}Experiencia Laboral{% endblock %}

{% block content %}
<div class="container">
    <h1 class="text-center mb-5">Experiencia</h1>
    <div class="row g-4 justify-content-center">
        {% for exp in experiencia %}
        <div class="col-md-5">
            <div class="card">
                <div class="card-body">
                    <h4 class="card-title">{{ exp.institucion }}</h4>
                    <h6 class="card-subtitle mb-2 text-muted">{{ exp.puesto }}</h6>
                    <p class="card-text">
                        <strong>Periodo:</strong> {{ exp.fecha_inicio }} - {{ exp.fecha_fin }}
                    </p>
                </div>
            </div>
        </div>
        {% endfor %}
    </div>
</div>
{% endblock %}
```
---
### **Paso 8: Ejecutar el Servidor Finalmente**

¡Ya casi terminamos! Asegúrate de que tu entorno virtual `(venv)` esté activo en la terminal.

1.  Verifica que todas tus imágenes estén en la carpeta `app_portafolio/static/images/`.
2.  Ejecuta el servidor:

```bash
python manage.py runserver
```

3.  Abre tu navegador y visita `http://127.0.0.1:8000/`.

¡Ahora deberías ver tu portafolio personal funcionando! Navega por las diferentes secciones para asegurarte de que todo se muestra correctamente.

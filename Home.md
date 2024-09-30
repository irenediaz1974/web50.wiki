**COMMERCE PROJECT**

***

# README

*En este proyecto se crea un sitio de para subastar productos.*

## Tips: :bulb:

### :point_right: Tarea 1

a. En el modelado se definen 8 tablas:  Subasta, Producto, Categoria, Oferta, subastado, Imagen, Comentarios, Watchlist. Ya existia la tabla User. Total: 9 Tablas.

***

[![Modelo de Datos](https://github.com/irenediaz1974/web50/blob/main/projects/2020/x/commerce/auctions.png)](#cómo-generé-esta-imagen)

Ver: [Cómo generé esta imagen](#cómo-generé-esta-imagen)


 En el caso de la tabla subastado hay que preveer que el mismo producto puede estar en varias subastas, por lo que la llave primaria de esta tabla seria una combinacion de dos llaves primarias de Producto y Subasta.
 Para implementarlo usé la clase Meta:

 ```python
 class Subastado(models.Model):
    id_subasta = models.ForeignKey(Subasta, on_delete=models.CASCADE)
    id_producto = models.ForeignKey(Producto, on_delete=models.CASCADE)

    class Meta:
        unique_together = (('id_subasta', 'id_producto'),)
 ```

 unique_together asegura que la combinación de id_subasta e id_producto sea única, actuando efectivamente como una clave primaria compuesta.
 :duck: **La clase Meta es una clase interna que puedes usar en tus modelos para definir opciones de modelo específicas. Por ejemplo, puedes usarla para especificar el nombre de la tabla de la base de datos, el orden de clasificación por defecto, si la combinación de algunos campos debe ser única (como en tu caso con unique_together), entre otras cosas. Es una forma de proporcionar metadatos adicionales a tu modelo.**
b. En el modelo del almacenamiento de la imagen del producto, utilicé segun recomendación de Duck la libreria Pillow.

```python
 class ImagenProducto(models.Model):
    id_producto = models.ForeignKey(Producto, on_delete=models.CASCADE)
    imagen = models.ImageField(upload_to='ruta/donde/guardar/imagenes')
    descripcion = models.TextField()
```

:duck: **Donde, upload_to es la ruta donde se guardarán las imágenes subidas. Django manejará automáticamente la subida de archivos y almacenará la ruta al archivo en la base de datos. Por favor, ten en cuenta que para usar ImageField, necesitarás tener instalada la biblioteca Pillow.**

```python
 pip install Pillow
```

c. Crear cuenta de superuser que permite acceder a la interface admin de Django

 ```python
 run python manage.py createsuperuser
 ```

d. :duck: **Django 3.2 introdujo una nueva configuración llamada DEFAULT_AUTO_FIELD para controlar el tipo de campo que se utiliza para las claves primarias automáticas. Antes de Django 3.2, el tipo de campo predeterminado era AutoField, que es un entero de 32 bits. Sin embargo, si tienes una gran cantidad de objetos, puedes quedarte sin valores. Por eso, Django 3.2 cambió el valor predeterminado a BigAutoField, que es un entero de 64 bits. Para eliminar que se cree por default la PK BigAutoField, debido a que mi BD es pequeña, debo:**

* Agregar en apps.py default_auto_field

```python
from django.apps import AppConfig

class AuctionsConfig(AppConfig):
    default_auto_field = 'django.db.models.AutoField' # Para que no cree BigAutoField por default
    name = 'auctions'
```

Revisar que en settings.py solo quede:
:bulb: Eliminé 'auctions' a sugerencia de Duck

```python
INSTALLED_APPS = [
    # otras apps aquí
    'auctions.apps.AuctionsConfig',  # tu configuración personalizada
]
```

e. Acciones en el modelo:

* Migrar el modelo: python manage.py makemigrations
* aplicar el modelo: python manage.py migrate

### Deshacer migraciones

```python
python manage.py migrate auctions 0001_initial
```

f. Trabajo con los campos fecha:

* Utilicé en el modelo: DateTimeField, para evitar el siguiente error a la hora de **migrate**

```python
RuntimeWarning: DateTimeField Oferta.o_fecha received a naive datetime (2024-06-06 06:08:14.107491) while time zone support is active
```

* :duck:
*Este aviso se refiere a que estás proporcionando una fecha y hora "naive" (ingenua), es decir, una que no tiene información de zona horaria, a un campo que espera una fecha y hora "aware" (consciente), es decir, una que tiene información de zona horaria.

Django utiliza zonas horarias en sus campos DateTimeField si la configuración USE_TZ está establecida como True. Si estás proporcionando una fecha y hora sin información de zona horaria, Django emitirá esta advertencia.

Para solucionar esto, puedes hacer que tu fecha y hora sean "aware" utilizando la función make_aware de Django. Aquí tienes un ejemplo de cómo podrías hacerlo:
`from django.utils.timezone import make_aware
from datetime import datetime

aware_datetime = make_aware(datetime.now())`*

* Para manipular los datos desde admin.py :
 debemos entrar los modelos que queremos utilizar en admin.py :

### Register your models here

admin.site.register(User)
admin.site.register(Subasta)
admin.site.register(Oferta)
admin.site.register(CategoriaProd)
admin.site.register(Producto)
admin.site.register(Subastado)
admin.site.register(ImagenProducto)
admin.site.register(ComentarioSubasta)
***

## :point_right: Tarea 2

a- Crear los modelos de formulario en forms.py

* Creo primeramente forms.py y le añado los formularios de cada tabla de la misma manera:

```python
from django import forms
from .models import Producto...

class ProductForm(forms.ModelForm):
    class Meta:
        model = Producto
        fields = '__all__' 
```

b- Crear la vista de añadir producto

* Para la imagen del producto instalé pillow. Ahora toca configurarlo:
:duck: **Primero, necesitas configurar MEDIA_URL y MEDIA_ROOT en tu archivo settings.py. MEDIA_ROOT es el directorio del sistema de archivos donde se guardarán los archivos cargados por los usuarios, y MEDIA_URL es la URL que se utilizará para referirse a estos archivos.**
:boom: Recordar añadirla a gitignore cuando vaya a submit el proyecto.

:duck: ### MEDIA_ROOT y MEDIA_URL son configuraciones en Django que se utilizan para manejar archivos de medios, como imágenes, que los usuarios de tu sitio web pueden subir. MEDIA_ROOT es la ubicación física en tu sistema de archivos donde estos archivos de medios se almacenarán. Por otro lado, MEDIA_URL es la URL base que Django usará para servir estos archivos de medios. Cuando se solicita un archivo de medios, Django busca el archivo en MEDIA_ROOT y luego lo sirve en una URL que comienza con MEDIA_URL.

Para configurar MEDIA_URL en tu archivo settings.py.
MEDIA_ROOT = os.path.join(BASE_DIR, '/media')
MEDIA_URL = '/media/'

## Cómo generé esta imagen

**IMPORTANTE Para ver el modelo ER de las BD de Sqlite3**

https://django-extensions.readthedocs.io/en/latest/graph_models.html

> 1. Instalar en S.O Graphviz software 
* pip install django-extensions
* pip install django-extensions
* pip install pyparsing pydot

2.- Agregar en settings.py

INSTALLED_APPS = [
    # some app
    'django_extensions',
]


GRAPH_MODELS = {
    'app_labels': ["auctions"],
    'include_models': ["Subasta", "Producto", "Categoria", "Oferta", "Subastado", "Imagen", "Comentarios", "Watchlist"],
    'group_models': True,
}

3.- Ejecutar

```python
python manage.py graph_models auctions -a --color-code-deletions --arrow-shape normal  -o auctions.png
```
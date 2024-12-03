##  Django REST Framework (DRF)

1. Instala Django REST Framework:

`pip install djangorestframework`

2. Añade 'rest_framework' a tu INSTALLED_APPS en settings.py:

```
INSTALLED_APPS = [
    ...
    'rest_framework',
]
```

3. Crea una API View en views.py:

```
from rest_framework.views import APIView
from rest_framework.response import Response


class MyAPIView(APIView):
    def get(self, request):
        data = {"message": "Hello, world!"}
        return Response(data)
```
4. Añade una URL para tu API en urls.py:

```
from django.urls import path
from .views import MyAPIView

urlpatterns = [
    path('api/myview/', MyAPIView.as_view(), name='my-api-view'),
]
```
## Seguridad de la Aplicación

Para proteger la información sensible, como las contraseñas de los usuarios, hemos implementado lo siguiente:

## Almacenamiento Seguro de Contraseñas

Una de las principales medidas de seguridad implementadas es el **almacenamiento seguro de las contraseñas mediante el uso de funciones de hash**. En lugar de almacenar las contraseñas en texto plano, utilizamos algoritmos de hashing para asegurar que las contraseñas sean irreversiblemente transformadas en valores hash antes de ser almacenadas en nuestra base de datos.

**Implementación del Hashing de Contraseñas**

Para hashear las contraseñas, hemos utilizado la función make_password de Django, que está diseñada para generar hashes seguros de las contraseñas utilizando algoritmos como PBKDF2.

El siguiente es el código que hemos implementado para asegurarnos de que las contraseñas se guarden de forma segura:

```python
from django.contrib.auth.hashers import make_password
from rest_framework import serializers
from django.contrib.auth import get_user_model

class UserSerializer(serializers.ModelSerializer):
    email = serializers.EmailField(required=True)
    username = serializers.CharField(required=True)
    password = serializers.CharField(min_length=8)

    class Meta:
        model = get_user_model()
        fields = '__all__'

    def validate_password(self, value):
        return make_password(value) 
```


**Proceso de Hashing de Contraseñas**

El proceso de hashing de contraseñas en nuestra aplicación sigue estos pasos:

**Recepción de la Contraseña:** Cuando un usuario crea una cuenta o cambia su contraseña, la contraseña en texto plano es recibida por el servidor.

**Generación del Hash:** Utilizamos la función make_password de Django para generar un hash seguro de la contraseña. Esta función aplica un algoritmo de hash seguro y añade un "salt" (valor aleatorio) a la contraseña antes de hashearla, garantizando que incluso contraseñas idénticas tendrán hashes diferentes.

**Almacenamiento del Hash:** El hash resultante es almacenado en la base de datos en lugar de la contraseña en texto plano.

Ejemplo de Contraseña Hasheada

A continuación, se muestra una captura de pantalla de nuestra base de datos donde se almacenan los hashes de las contraseñas de los usuarios:

![image](https://github.com/ISPC-Proyecto-Final/practica-ispc-proyecto-libreria-pluton/assets/91499396/8628cb02-a4ad-4c2f-8eb7-1c679c1661f7)




**Verificación de Contraseñas**

Cuando un usuario intenta iniciar sesión, seguimos estos pasos para verificar su contraseña:

**Recepción de la Contraseña:** La contraseña en texto plano ingresada por el usuario es recibida por el servidor.

**Comparación del Hash:** Utilizamos la función de autenticación de Django, que compara la contraseña ingresada con el hash almacenado en la base de datos.

**Autenticación:** Si la comparación es exitosa, el usuario es autenticado; de lo contrario, se rechaza la solicitud de inicio de sesión.

Al hashear las contraseñas, incluso si un atacante obtiene acceso a la base de datos, no podrá recuperar las contraseñas originales sin realizar un esfuerzo significativo. Esto agrega un aporte importante de seguridad a nuestra aplicación.


***

## Autenticación Segura

Hemos desarrollado un sistema de autenticación que mejora la seguridad de nuestra aplicación. Este sistema utiliza tokens de autenticación para validar las sesiones de los usuarios de manera segura.

**Implementación del Sistema de Autenticación**

El sistema de autenticación se basa en la clase CustomAuthToken, que extiende ObtainAuthToken de Django Rest Framework. A continuación, se muestra el código de la implementación:

```python
from rest_framework.authtoken.views import ObtainAuthToken
from rest_framework.authtoken.models import Token
from rest_framework.response import Response
from .serializers import AuthTokenSerializer

class CustomAuthToken(ObtainAuthToken):
    serializer_class = AuthTokenSerializer

    def post(self, request, *args, **kwargs):
        serializer = self.serializer_class(data=request.data,
                                           context={'request': request})
        serializer.is_valid(raise_exception=True)
        user = serializer.validated_data['user']
        token, created = Token.objects.get_or_create(user=user)
        return Response({
            'id_user': user.id_user,
            'last_login': user.last_login,
            'is_superuser': user.is_superuser,
            'username': user.username,
            'first_name': user.first_name,
            'last_name': user.last_name,
            'is_staff': user.is_staff,
            'is_active': user.is_active,
            'date_joined': user.date_joined,
            'email': user.email,
            'telephone_number': user.telephone_number,
            'telephone_area_code': user.telephone_area_code,
            'document': user.document,
            'address_province': user.address_province,
            'address_location': user.address_location,
            'address_street': user.address_street,
            'postal_code': user.postal_code,
            'token': token.key,
        })

```

**Descripción del Proceso de Autenticación**

**Recepción de Credenciales:** El usuario envía sus credenciales (nombre de usuario y contraseña) al endpoint de autenticación.

**Validación de Credenciales:** Las credenciales se validan utilizando el AuthTokenSerializer. Si son válidas, se obtiene el usuario correspondiente.

**Generación de Token:** Se genera un token de autenticación utilizando Token.objects.get_or_create(user=user). Si el token ya existe, se reutiliza; de lo contrario, se crea uno nuevo.

**Respuesta de Autenticación:** Se devuelve una respuesta JSON que incluye información relevante del usuario y el token de autenticación.

**Beneficios del Uso de Tokens**

**Seguridad Mejorada:** Los tokens de autenticación son más seguros que las sesiones tradicionales porque no requieren almacenamiento del estado en el servidor.
**Escalabilidad:** Facilitan la autenticación en aplicaciones distribuidas y escalables, como las que utilizan microservicios.
**Flexibilidad:** Pueden ser fácilmente invalidados y regenerados sin afectar las credenciales del usuario.

**Ejemplo de Respuesta JSON**

A continuación, se muestra un ejemplo de la respuesta JSON que devuelve el sistema de autenticación al validar correctamente las credenciales del usuario:

```json
{
    "id_user": 1,
    "last_login": "2024-06-04T12:34:56Z",
    "is_superuser": false,
    "username": "fedemorel",
    "first_name": "Fede",
    "last_name": "Morel",
    "is_staff": false,
    "is_active": true,
    "date_joined": "2023-01-01T12:00:00Z",
    "email": "fedemorel@gmail.com",
    "telephone_number": "27865432",
    "telephone_area_code": "11",
    "document": "40987654",
    "address_province": "Buenos Aires",
    "address_location": "CABA",
    "address_street": "Chacabuco 380",
    "postal_code": "1000",
    "token": "abcd1234efgh5678ijkl9012mnop3456"
}
```

**Importancia de la Autenticación Segura**

Implementar un sistema de autenticación seguro es fundamental para proteger la integridad y la privacidad de los datos de los usuarios. Al utilizar tokens de autenticación, nos aseguramos de que las sesiones de los usuarios sean manejadas de manera segura y eficiente, reduciendo el riesgo de accesos no autorizados y mejorando la experiencia general del usuario.
## Seguridad de la Aplicación

Para proteger la información sensible, como las contraseñas de los usuarios, hemos implementado lo siguiente:

#### Almacenamiento Seguro de Contraseñas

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


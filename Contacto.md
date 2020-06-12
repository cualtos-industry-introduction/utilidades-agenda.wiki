# Clase contacto
Contiene los campos básicos para almacenar la información de contacto para el proyecto "agenda simple".

## Configuración de importación
```python
import contacto.Contacto
```

## Creación de instancias
Para crear una instancia, asigna una variable al constructor `Contacto`, que requiere como parámetro la información de contacto, la cual puede ser uno de los siguientes tipos de datos
- info -> str : Una cadena de texto con el nombre del contacto, los demás parámetros se crean con valores vacíos
- info -> dict : Un diccionario que contenga los siguientes campos  
    - nombre -> str
    - empresa -> str
    - correo -> str
    - telefono -> str
    - nota -> str   
```python
# Contacto construido con nombre como argumento
contacto = Contacto('Juan')
# Contacto construido con diccionario como argumento
info = {"nombre": "Juan", "empresa": "ABC", "correo": "juan@abc.com", "telefono": "0000000000", "nota": ""}
nuevo_contacto = Contacto(info)
```
## Edición de datos de contacto
Con un contacto creado, es posible acceder a sus detalles y cambiar los valores almacenados. Cada atributo es accesible mediante la notación de punto `contacto.<atributo>`
 ```python
nuevo_contacto.nombre = "Nuevo nombre"
nuevo_contacto.nota = "Nueva nota"
```

## Obtención de diccionarios desde un objeto Contacto
Para acceder a todos los campos de un contacto existente en formato diccionario puedes utilizar la función `obtenerDatos()`  
```python
info = nuevo_contacto.obtenerDatos()
print(info)
>>> {"nombre": "Juan", "empresa": "ABC", "correo": "juan@abc.com", "telefono": "0000000000", "nota": ""}
```

## Documentación de métodos

- **info** -> dict ->
    - nombre -> str
    - empresa -> str
    - correo -> str
    - telefono -> str
    - nota -> str
# Utilidad agenda
## Inicio rápido
El módulo agenda es una utilidad para crear una agenda y almacenar datos de contactos en un archivo de texto.
Cada agenda se crea con un nombre específico definido al momento de instanciar un objeto, por lo cual es posible obtener los datos de una agenda guardada anteriormente así como crear múltiples agendas independientes.

###  Configuración de importación
Para importar el módulo Agenda en tu código añade la siguiene linea al inicio del archivo.  
```python
import agenda.Agenda
```

### Creación de nuevas instancias
Para crear nuevas instancias de agenda, crea una nueva variable cuyo valor sea una nueva instancia del constructor agenda, con el nombre de la agenda como parámetro, el nombre debe ser una cadena de texto.  
```python
nueva_agenda = Agenda("nueva_agenda")
```
Al instanciar una agenda con un cierto nombre, el código automáticamente carga los datos anteriormente guardados en cualquier agenda con el mismo nombre.

### Obtención de lista de contactos
Para obtener una lista de contactos (instancias de Contacto) se provee de la función `obtenerContactos()`.
```python
contactos = nueva_agenda.obtenerContactos()
```
_Observaciones:_
- Donde `contactos` es una variable tipo lista

### Edición de datos de lista de contactos
El método `obtenerContactos()` devuelve una copia de los contactos almacenados actualmente en la agenda, pero no permite la modificación de los datos directamente.
Para editar los datos es necesario realizar todos las modificaciones y adiciones en la una variable que contenga la lista de contactos y al terminar la edición, guardar los cambios en la agenda mediante el método `agregarContactos()`, éste método admite únicamente listas de contactos (instancias de Contacto).
```python
nueva_agenda = Agenda('nueva_agenda')
contactos = nueva_agenda.obtenerContactos()
# Todos los cambios a contactos se efectúan en este espacio
nueva_agenda.agregarContactos(contactos)
nueva_agenda.guardar()
```

## Documentación de métodos
### Agenda.__init__() _constructor_
Crea un nuevo objeto agenda bajo el nombre provisto como argumento.
#### Parámetros
- **nombre** -> str  
#### Atributos
- nombre -> str : Nombre de la agenda
- contactos -> list : Lista de contactos
- archivo -> str : Nombre de archivo
  
### cargar()
Carga lista de contactos desde un archivo creado previamente (en caso de existir). Utiliza el nombre de la agenda para localizar los archivos guardados previamente.
#### Parametros
- () -> Ninguno
#### Valor de retorno
- () -> Ninguno

### guardar()
Guarda lista de contactos a un archivo utilizando el nombre de la agenda como identificador, en caso de no existir ningún archivo con ese nombre, lo crea automáticamente, en caso de existir, sobreescribe su contenido.
#### Parametros
- () -> Ninguno
#### Valor de retorno
- () -> Ninguno

### agregarContacto()
Agrega un nuevo contacto a la lista de contactos interna
#### Parametros
- **contacto** -> `str` : Nombre del contacto
- **contacto** -> `Contacto` : Contacto existente
#### Valor de retorno
- () -> Ninguno
#### Excepciones
- `TypeError` : Devuelve este error cuando se proporciona un tipo de dato no válido
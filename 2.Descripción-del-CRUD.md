# Datos sobre el CRUD

## Lenguaje De Programación Utilizado

Para la creación de CRUD se ha optado por trabajar con el lenguaje de programación Python para realizar la conexión con la base de datos, ya que nos ofrece librerías que nos facilita la creación del CRUD y nos permite trabajar de una manera más optima

## Librerias Usadas

En este trabajo se han utilizado las siguientes librerías

`mysql.connector`

Esta libreria nos permite conectarnos a Mysql, y con ayuda de las siguientes funciones:

```Python
mydb = mysql.connector.connect( 

    host="<host del servidor en el cual trabajaremos>"
    user="<nuestro usuario del servidor de Mysql>",
    password="contraseña del servidor de Mysql",
    database="nombre de la base de datos"

)

mycursor = mydb.cursor() ### La variable mycursor es un objeto que nos permite interactuar con la base de datos, en este caso
                         ### para interactuar con las consultas Mysql
```

`prettyTable `

Esta librería nos ayudara a presentar de una manera más agradable para el usuario los datos de las diferentes entidades de la siguiente manera:


```Python
table = PrettyTable(["CustomerID", "CustomerName", "ContactName", "Address", "City", "PostalCode", "Country"])
```
Para obtener los datos de forma tabular, se utiliza `PrettyTable` y se especifican los nombres de las columnas las cuales queremos visualizar 


# Sprint 2
## FUNDAMENTACIÓN 
Web scraping es una técnica que emplea diferentes tecnologías para extraer datos o información de una página web. Se usa para recoger datos sin estructura y convertirlos en datos estructurados para posteriormente ser tratados en bases de datos u hojas de cálculo.
Otra forma de obtener datos es a través de una api por intermedio de una librería.
Cómo futuros científicos de datos, es fundamental entender la forma de manipulación de los datos para su posterior procesamiento.

## PROPÓSITOS
* Comprender el uso de WebScraping.
* Comprender el uso de api usando YFinance e Investpy
* Otras fuentes de datos.
* Manipulación de archivos y tablas.

## OBJETIVOS 
* Se desea comparar valores de cotizaciones entre algunas fuentes de datos del mercado financiero.
* En esta oportunidad obtendremos datos de una tabla desde una página web: [Bolsa de Madrid](https://www.bolsamadrid.es/esp/aspx/Mercados/Precios.aspx?indice=ESI100000000)
* La consigna es desarrollar aplicación en Python tomando datos de página web haciendo “WebScraping”, guardado de datos en archivo csv y presentando los datos en una tabla.
* Obtener datos via yahoo Finance usando yFinance  e Investpy.
* Una vez tomados los datos de la bolsa, deberán identificar las 2 cotizaciones de mayor ganancia y de mayor perdida.
* Hacer una comparativa de precios de cotización entre los dos orígenes de datos.[Actividades]( https://github.com/ISPC2020/1erProyectoPP12021))

## INSTALACIÓN
### Instalar
* Python
* Librerías

### Crear entorno virtual
En la terminal, creamos el entorno virtual con la siguiente línea:

`python3 -m venv jupyter`
### Activación
Para activar el entorno virtual, ejecutamos

_Windows_

`jupyter\Scripts\activate.bat`

_Linux_

`source jupyter/bin/activate`
**Instalación de los paquetes necesarios**

`python -m pip install -r requirements.txt`

### Si da error en windows: [Más información](https://stackoverflow.com/questions/4750806/how-can-i-install-pip-on-windows#12476379)

 Intenta añadir al PATH la localización de pip. Prueba a meter el full path: 
`C:\Python39\Scripts\pip`

Confirmar tecleando en la consola de python:

`pip import`

**Windows Vista:** Para que python funcione en Windows Vista tenemos que añadirlo al “path” de manera que al escribir “python” en la linea de comandos (CMD) lo reconozca. Añadir a PATH significa decirle al ordenador dónde tiene que buscar el progama python.

**Instalar módulos python con pip**
Teclear:

`pip install nombre_del_modulo`

Si da error, tecleando

`C:\Python39\Scripts\pip install nombre_del_modulo`

Windows 10: para instalar un paquete, usar 
`py -m pip install nombre_del_modulo`


### Instalación en Linux
**Instalar python**
Abre una terminal
Comprueba si ya tienes instalado python tecleando:

`python -version`

Si no lo tienes instalado teclea:

`sudo apt-get install python`

**Instalar pip**

Abre una terminal
Entra en la consola de python tecleando:

`python`

Comprueba que tienes pip instalado:

`pip import`

Si no lo tienes, ejecuta:

`sudo apt-get install python-pip`


# Recursos de interés
## Editores de código
* VSCode
* Google Colab
* Jupyter

## Módulos de Python
* Requests
* BeautifulSoup
* Numpy
* Pandas
* investpy
* yFinance


##  EJECUCIÓN DE [CONSIGNAS](https://github.com/ISPC2020/1erProyectoPP12021)
### Bolsa de Madrid
* Obtener cotizaciones de la bolsa de Madrid
* Guardar archivo CSV
* Identificar valores de menor y mayor ganancias.
* Graficar
* Realizar consignas orientadas a POO

### yFinance
* Obtener datos de yFinance
* Guardar archivo CSV
* Identificar valores de menor y mayor ganancias.
* Graficar
* Realizar consignas orientadas a POO

### Investpy
* Obtener datos de Investpy
* Guardar archivo CSV
* Identificar valores de menor y mayor ganancias.
* Graficar
* Realizar consignas orientadas a POO



# Sprint 3

##  FUNDAMENTACIÓN
Aplicación de integración de conceptos de las materias programación y base de datos.

## PROPÓSITO:
* Comprender el uso de  MySQL
* Comprender el uso de MongoDB
* Concepto de SQL Y NoSQL
* Tipos de bases de datos
* Diferencias
* Ventajas y Desventajas de NoSQL
* Implementación de CRUD con MongoDB en Python

##  OBJETIVOS
* Descargar  base de datos y cargar en MySql y Mongo DB
* Instalar pymysql y pymongo para poder conectarnos desde Python.

##  INSTALACIÓN
**Python**
**Mongo DB**
**MySQL**

###  Recursos de interés

**Editores de código**
* VSCode
* Google Colab

**Base de datos a trabajar**
[Base de datos](https://dev.mysql.com/doc/employee/en/employees-installation.ht)


##  EJECUCIÓN DE CONSIGNAS
*[Ejercicios](https://github.com/narcisoperez/8vaSemanaBase_de_Datos_070721/blob/main/08SemanaBasedeDatos_070621.ipynb) a desarrollar *implementacion de MySQL y Mongo DB

**Python - MySql**
* Instalar pymysql para poder conectarnos desde Python
* Realizar la conexion a la BBDD employees
* Obtenemos los datos de la tabla employees
* Obtenemos los datos de la tabla employees que sean mujeres
* Insertamos un valor en la tabla employees

**Python -MongoDB**
* Conexión de python con MongoDB
* Creación de coleccion
* Función find ()
* Función Update
* Función Indexing
* Funcion Delete ( )


# Dificultades presentadas a lo largo del proyecto:
* Conexión de Google Colab con base da datos de mysql

https://cloud.google.com/architecture/setup-mysql

https://colab.research.google.com/github/jedgarr99/Python/blob/master/ConectarASql.ipynb


* Conexión de archivos dumps en mysql
* Instalación de librerías ([Requeriments](https://github.com/pptscdia2021/pp12021grupo2_a1-pp12021grupo2_a1/blob/master/requirements.txt))-entorno virtual con windows.






# Grupo 2 | AULA 1


# Sprint 1

El objetivo del Sprint 1 de la materia Práctica Profesionalizante fue conocer el manejo de GitHub y programas básicos en Python de operaciones matemáticas.

## Objetivos
**GitHub**:
- Crear un repositorio
- Sincronizar remoto y local
- Clonar repositorio
- Remoto y local sincronizado
- Cargar en Project las tareas
- Cargar el Canva en Project
- Crear Issues de las tareas
- Asignar issues a los intengrantes de equipo
- Crear ramas para cada uno
- Crear un milestone
- Programar estructura de programa con `main`. 
- Poner un `print` y probar.
- Hacer un `add`,  `commit` y un `push`
- Verificar remoto actualizado con `main.py`
- Pasar Issue a Done 
- Cerrar issues

**Funciones**

Crear un programa en Python que tendrá 3 o 4 funciones:  
- Suma, 3 parámetros, devuelve la suma de los 3.  
- Resta, 2 parámetros, devuelve la resta de los 2. 
- Producto, 4 parámetros, devuelve el producto de los 4.  
- Imprimir, 2 parámetros, texto y valor, devuelve la impresión de los valores pasados.
 

Cada uno de los integrantes clonó el repositorio en su computadora y se realizó la creación de las ramas de acuerdo las issues asignadas.

Realizamos las funciones individualmente y por último realizamos un main para poder ejecutarlo de acuerdo a las llamadas que se realicen de las funciones.

# Sprint 2

En el Sprint 2 el objetivo fue utilizar **Webscraping** que es una técnica que emplea diferentes tecnologías para extraer datos o información de una página web. Se usa para recoger datos sin estructura y convertirlos en datos estructurados para posteriormente ser tratados en bases de datos u hojas de cálculo.

Otra forma de obtener datos es a través de una **API** por intermedio de una librería.

Cómo futuros científicos de datos, es fundamental entender la forma de **manipulación de los datos** para su posterior procesamiento.

## Objetivos
* Comprender el uso de WebScraping.
* Comprender el uso de api usando YFinance e Investpy
* Otras fuentes de datos.
* Manipulación de archivos y tablas.
* Programación Orientada a objetos

Lo primero que realizamos fue comparar valores de cotizaciones entre algunas fuentes de datos del mercado financiero. 

Utilizamos Webscrapping y APIS como:
- [Bolsa de Madrid](https://www.bolsamadrid.es/esp/aspx/Mercados/Precios.aspx?indice=ESI100000000)
- [yFinance](https://es.finance.yahoo.com/)
- [investPY](https://es.investing.com/)

Para **Webscraping** utilizamos la librería `BeatifulSoup` para poder obtener los datos de una tabla desde la página web de la [Bolsa de Madrid](https://www.bolsamadrid.es/esp/aspx/Mercados/Precios.aspx?indice=ESI100000000).
Realizamos un `for` para recorrer la tabla (con su correspondiente `id: ctl00_Contenido_tblAcciones`) para obtener todos los datos de las Acciones.

Luego, guardamos los datos en un archivo `csv` presentando los mismos en formato de tabla.

Los datos de la tabla estaban como `String`, usamos `replace` para pasarlo a `float`, eliminamos los datos NaN y lo guardamos en un DataFrame para obtener la **mayor ganancia** y la **mayor pérdida** del día.

Realizamos un gráfico de las Ultimas Ganancias o Perdidas de las Acciones del dia.



Para **yFinance** instalamos la librería `yFinance` ya que requiere usar una API. Utilizamos `tickers` de `period` de `1d` (periodo de un dia). Utilizamos como ejemplo la Acción **BBVA** para guardar los datos en `csv`


Para **investPy** instalamos la librería `investpy` ya que requiere usar una API. Utilizamos la función `get_stock_recent_data` que retorna en dataframe los valores de la acción. Los parámetros utilizados fueron: 

```python 
investpy.get_stock_recent_data(stock='bbva', country='spain', as_json=False, order='ascending', interval='Daily')
```
Utilizamos como ejemplo la Acción **BBVA** para guardar los datos en `csv`

## Programación Orientada a Objetos
```bash
├── POO
   ├── csv
   │   ├── DatosWebscraping.csv
   │   ├── Finance.csv
   │   ├── investypy.csv
   │   └── yFinance.csv
   ├── POO_graficos.py
   ├── POO_investpy.py
   ├── POO_main.py
   ├── POO_webscrapin.py
   └── POO_yFinance.py

```

Para mejor manipulación de los datos obtenidos de las consignas anteriores, usamos **POO**:

Para ello, creamos los programas `POO_investpy.py`,`POO_webscrapin.py` y `POO_yFinance.py` con sus correspondientes clases como:
```python 
class webscraping()
``` 
```python 
class investpy()
```
```python
class yFinance()
```
Cada una de las clases tiene su constructor y los métodos como: 
```python 
def toDF()
```
```python 
def toCSV()
```
```python 
def maximos()
```
```python 
def minimos()
```
Luego realizamos los gráficos comparativos en `POO_graficos.py` de Mayor Ganancia y Mayor Perdida en **barra** utilizando las tres funciones anteriores.

En `main.py` importamos las funciones anteriores que retorna los DataFrame, la acción de Mayor Ganancia y Mayor Perdida del día de cada DataFrame, sus CSV y los gráficos comparativos. Usamos de ejemplo estas tres acciones:
- BBVA
- TELEFONICA
- SANTANDER

# Sprint 3

## Instalación Previa 
* Python
* MongoDB 
* MySQL

## Objetivo
* Comprender el uso de **MySQL**
* Comprender el uso de **MongoDB**
* Concepto de **SQL** Y **NoSQL**
* Tipos de bases de datos
* Diferencias
* Ventajas y Desventajas de **NoSQL**
* Implementación de CRUD con MongoDB en Python
* Descargar  base de datos y cargar en **mySQL** y **MongoDB**
* Instalar `pymysql` y `pymongo` para poder conectarnos desde Python

En este Sprint 3 aplicamos los conceptos de la materia Programación I y Base de Datos.
Utilizamos la siguiente Base de Datos: [Employees](https://dev.mysql.com/doc/employee/en/employees-installation.html) para poder hacer consultas en mySQL. 

**MySql en Python**
* Instalar pymysql para poder conectarnos desde Python
* Realizar la conexión a la BBDD employees
```sql
try:
    conexion = pymysql.connect(host='localhost',
                               user='root',
                               password='root',
                               db='employees')
    print("Conexión correcta")
except (pymysql.err.OperationalError, pymysql.err.InternalError) as e:
    print("Ocurrió un error al conectar: ", e)
```
* Obtenemos los datos de la tabla employees
```sql
SELECT * FROM employees;
```
* Obtenemos los datos de la tabla employees que sean mujeres
```sql
SELECT * 
FROM employees 
WHERE gender ='F';
```
* Insertamos un valor en la tabla employees
```sql
try:
    with conexion.cursor() as cursor:
        consulta = "INSERT INTO employees(emp_no, birth_date, first_name, last_name, gender, hire_date) VALUES (%s, %s, %s, %s, %s, %s);"
        # Podemos llamar muchas veces a .execute con datos distintos
        cursor.execute(consulta, ('00001', '1985-01-01','Pepe', 'Pe', 'M', '1985-01-01'))
    conexion.commit()
    print("El dato se ingresó correctamente")
except:
    print('No se pudo cargar el dato')
```

**MongoDB en Python**
* Conexión de Python con MongoDB
```sql
uri = 'localhost'
client = pymongo.MongoClient(uri,27017)
db = client['beltqgh7fx6sbpu']
```
* Creación de colección
```sql
collection = db['income']
```
* Función find()
```sql
ageover39 = collection.find({"'age'":{"$gt" : 39}})
busqueda = collection.find_one()
ageover39.count()
age_updated = collection.find({"'age'": 38})
age_updated.count()
```
* Función Update
```sql
collection.update_one({"'age'": 38},
        {
        "$set": {
            "'capital-gain'":999,
            "'capital-loss'":999,
                }
        })
```
* Función Indexing
```sql
index_result = db.profiles.create_index([("'age'",pymongo.ASCENDING)],unique = False)
```
* Función Delete()
```sql
collection.delete_many({});
```

## Dificultades 
- Pasar los valores string a float
- Realizar los gráficos
- Conexión de Google Colab con base de datos de mysql (SOLUCIÓN: usamos MARIADB)
- Conexión de archivos dumps en mysql
- Instalación de librerías ([Requeriments](https://github.com/pptscdia2021/pp12021grupo2_a1-pp12021grupo2_a1/blob/master/requirements.txt))- Entorno virtual con Windows.
- Sincronización de distintos tickets
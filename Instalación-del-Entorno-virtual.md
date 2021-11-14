# Entorno Virtual

Para crear el proyecto Python utilizamos un entorno virtual.

Un entorno virtual es una herramienta que ayuda a mantener separadas las dependencias requeridas por diferentes proyectos al crear entornos virtuales de python aislados para ellos. Esta es una de las herramientas más importantes que utilizan la mayoría de los desarrolladores de Python.

##** Creación de entornos virtuales**
Algunas herramientas para manejar virtualenvs:
- Virtualenv (la que vamos a utilizar)
- Python venv (viene con python)
- Conda
- Pipenv

**Virtualenv**
- `virtualenv` es una herramienta para crear entornos Python aislados.                              
- Desde Python 3.3, un subconjunto se ha integrado en la biblioteca estándar bajo el módulo `venv`.
- Sin embargo `venv` no ofrece todas las características de `virtualenv` (por ejemplo, no puede crear entornos virtuales para otras versiones de Python).
- Las herramientas en general como tal aún pueden preferir usar `virtualenv` por su facilidad de actualización (a través de pip), manejo unificado de diferentes versiones de Python y algunas características más avanzadas.

**Debian o Ubuntu**
```bash
sudo apt-get install python3-pip
```
```bash
sudo apt-get install python3-virtualenv
```

**Creación de los entornos virtuales**
```bash 
virtualenv jupyter
```
```bash 
virtualenv -p /usr/bin/python3.9 jupyter
```
```bash
virtualenv -p $(which python3.9) jupyter
```

### Activando entornos virtuales

**Debian o Ubuntu**
```bash
virtualenv jupyter
```

```bash
source jupyter/bin/activate
```

**Windows**

```bash
jupyter\Scripts\activate.bat
```
**Recomendación**: Usar `virtualenvwrapper`

## **Freezing** 
- Luego de instalar paquetes dentro del env activado pueden listarse con `pip list`
- Para freezar un paquete suele utilizarse 
```bash
pip freeze > requirements.txt
```
- Para instalar los paquetes congelados se usa 
```bash 
pip install -r requirements.txt
```

Hay una herramienta muy interesante llamada `pipdeptree` 
```bash 
pip install pipdeptree
```

la cual lista las dependencias de los paquetes instalados con pip.

`pipdeptree` puede hacer un requirements.txt mucho más limpio con el comando

```bash 
pipdeptree | grep -P '^\w+' > requirements.txt
```

## En Windows 
Si da error en windows: [Más información](https://stackoverflow.com/questions/4750806/how-can-i-install-pip-on-windows#12476379)

 Intenta añadir al PATH la localización de pip. Prueba a meter el full path: 
`C:\Python39\Scripts\pip`

Confirmar tecleando en la consola de python:

```bash
pip import
```

**Instalar Python**

Abre una terminal
Comprueba si ya tienes instalado python tecleando:

```bash
python3 -version
```

Si no lo tienes instalado teclea:

```bash
sudo apt-get install python3
```

**Instalar pip**

Abre una terminal
Entra en la consola de python tecleando:

```bash
python3
```

Comprueba que tienes pip instalado:

```bash
pip import
```

Si no lo tienes, ejecuta:

```bash
sudo apt-get install python-pip
```

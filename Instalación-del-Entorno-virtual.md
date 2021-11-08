# INSTALACIÓN
### Instalar
* Python
* Librerías

### Crear entorno virtual
En la terminal, creamos el entorno virtual con la siguiente línea:

```bash
python3 -m venv jupyter
```
### Activación
Para activar el entorno virtual, ejecutamos

_Windows_

```bash
jupyter\Scripts\activate.bat
```

_Linux_

```bash
source jupyter/bin/activate
```

**Instalación de los paquetes necesarios**

```bash
python -m pip install -r requirements.txt
```

Si da error en windows: [Más información](https://stackoverflow.com/questions/4750806/how-can-i-install-pip-on-windows#12476379)

 Intenta añadir al PATH la localización de pip. Prueba a meter el full path: 
`C:\Python39\Scripts\pip`

Confirmar tecleando en la consola de python:

```bash
pip import
```

**Windows Vista:** Para que python funcione en Windows Vista tenemos que añadirlo al “path” de manera que al escribir “python” en la linea de comandos (CMD) lo reconozca. Añadir a PATH significa decirle al ordenador dónde tiene que buscar el progama python.

**Instalar módulos python con pip**
Teclear:

```bash
pip install <nombre_del_modulo>
```

Si da error, tecleando

```bash
C:\Python39\Scripts\pip install <nombre_del_modulo>
```

Windows 10: para instalar un paquete, usar 

```bash
py -m pip install <nombre_del_modulo>
```


### Instalación en Linux
**Instalar python**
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


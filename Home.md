## Hacer un script de instalación ubuntu

Autor: José Daniel Cardona Nogueira

# 1. Introducción

Los script son archivos donde ingresamos instrucciones y estas instrucciones se comunica con nuestro sistema operativo. Con ellos podemos realizar un sin fin de procesos, en mi caso cree un script para automatizar las post-instalaciones de aplicaciones en Ubuntu-Linux después de instalar el sistema operativo.

# 2. Que voy a instalar o hacer

- Actualización del sistema
- Paquetes restringidos de Ubuntu (formato de propiedad y codecs).
- Plugin de flash
- Soporte para DVD encriptados
- Soporte para aplicaciones de compresión
- gdebi
- open ssh servidor y cliente
- htop
- samba
- instalar chromium
- Depurar paquetes antiguos

Estos son los paquetes que mas utilizo o que no deben faltarme, ya ustedes pueden realizar una búsqueda en internet de como instalar el programa que usted necesita por la terminal, ya que para que el script funcione el contenido del mismo deben ser por línea de comandos, a continuación de como se hace:

# 3. Crear mi script

* Vamos primero a real izarlo por el modo gráfico, posteriormente explicare. 
Abrimos un editor de texto plano (no aplica aplicaciones de ofimática como LibreOffice, WPS, FreeOffice, etc) en este caso recomiendo gedit (editor de textos).

* La primera linea que vamos a escribir es:
#!/bin/bash

* Ahora digitemos por renglones los comandos de cada instalación nombradas en el punto 2 anteponiendo el comando sudo, quedando de la siguiente manera:

![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/guardar1.png?raw=true)

guardamos el archivo con la extención sh; ejemplo: ubuntu_daniel.sh (recomiendo guardarlo con un nombre que no tenga mayúsculas y/o espacios entre caracteres, ya que ubuntu si los reconoce)

![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/guardar2.png?raw=true)

Al quedar guardado con la extensión "sh" verán que el contenido del archivo tendrá en algunos textos colores diferentes de forma automática, como se muestra en la siguiente imagen:

![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/guardar3.png?raw=true)

* El color azul: significa un comentario, que es solo visible dentro del script y no realizara ningún cambio o ejecutara ninguna sentencia al sistema operativo; es solo informativo.

* El color rojo: nos identifica un comando que reconoce nuestro sistema operativo y este si afecta el sistema operativo.

* Color negro: son comandos que no son propios del sistema operativo pero en conjunto de los comandos del sistema ejecutara alguna acción.

ingresamos a nuestra terminal, nos ubicamos en el directorio donde guardamos nuestro script y vamos a darle permisos de ejecución, el comando es:

chmod -x ubutu_daniel.sh

![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/permisos.png?raw=true)

![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/permisos2.png?raw=true)

Note que el archivo cambia el color, inicialmente lo vimos de color blanco, ahora nos aparece de color verde:

![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/permisos3.png?raw=true)

ahora podemos guardar nuestro script en un pendrive (memoria usb) y ejecutarlo después de formatear e instalar nuestro ubuntu por primera vez, para ejecutarlo debemos ubicarnos donde lo tenemos guardado y lo ejecutamos de la siguiente manera:

./ubuntu_daniel

y presionamos la tecla enter.

![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/ejecutar.png?raw=true)

4. Tips adicionales

* si queremos agregar cuadros de diálogos como informativos o un cuadro para ingresar la contraseña de sudo utilizaremos la aplicación Zenity, en este caso lo usare para solicitar la contraseña de sudo y un mensaje de finalización de la instalación, esto seria de la siguiente manera:

#!/bin/bash
while ! zenity --password| sudo -S cat /dev/null >/dev/null; do
    if $(zenity --question --text="Contraseña incorrecta, ¿Desea cancelar la instalación?"); then
      echo "No hay entrada de la aplicación"
      return; exit
    fi
  done
    echo "$appEntry" | sudo -S tee ${launcher}
    sudo
sudo apt update
sudo apt install ubuntu-restricted-extras
sudo apt-get install flashplugin-installer
sudo apt install libdvdread4
sudo /usr/share/doc/libdvdread4/install-css.sh
sudo apt-get install rar unace p7zip p7zip-full p7zip-rar unrar lzip lhasa arj sharutils mpack lzma lzop cabextract
sudo apt-get install gdebi
sudo apt-get install htop
sudo apt-get install openssh-server
sudo apt-get install openssh-client
sudo /etc/init.d/ssh start
sudo apt-get samba
sudo service smbd start
sudo apt-get install chromium-browser
sudo apt-get autoremove

zenity --info \

--text="Instalacion Exitosa, gracias por usar el script"

* También podemos mejorar el aspecto interno de nuestro script con comentarios (para los comentarios se debe poner al iniciar cada renglón el signo númeral #) y separando en renglones los comandos:

#!/bin/bash

while ! zenity --password| sudo -S cat /dev/null >/dev/null; do
    if $(zenity --question --text="Contraseña incorrecta, ¿Desea cancelar la instalación?"); then
      echo "No hay entrada de la aplicación"
      return; exit
    fi
  done
    echo "$appEntry" | sudo -S tee ${launcher}
    sudo

#Actualización del sistema

sudo apt update

#Instalación de paquetes restringidos

sudo apt install ubuntu-restricted-extras

#Plugin de flash

sudo apt-get install flashplugin-installer

#Soporte para DVD encriptados

sudo apt install libdvdread4
sudo /usr/share/doc/libdvdread4/install-css.sh

#Soporte para aplicaciones de compresión

sudo apt-get install rar unace p7zip p7zip-full p7zip-rar unrar lzip lhasa arj sharutils mpack lzma lzop cabextract

#Instalación de gdebi

sudo apt-get install gdebi

#Instalación de htop

sudo apt-get install htop

#open ssh servidor y cliente

sudo apt-get install openssh-server
sudo apt-get install openssh-client
sudo /etc/init.d/ssh start

#instalación de samba

sudo apt-get samba
sudo service smbd start

#instalación de chromium

sudo apt-get install chromium-browser

#Depurar paquetes antiguos

sudo apt-get autoremove

zenity --info \

--text="Instalacion Exitosa, gracias por usar el script"

# Instalación de Docker y Docker Compose
  
## Windows
Para Windows, Docker se puede correr de distintas maneras, una es configurar el WSL 2 (Windows Subsystem Linux 2, que permite correr Linux dentro de Windows) o usar una maquina virtual con algún distro (recomendaría Ubuntu), o usar Docker con Powershell (cambian algunas cosas pero no creo que afecte el funcionamiento).  

Antes de ejecutar el instalador, nos tenemos que asegurar de que el [Hyper-V](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v) este activado (porque ayuda a crear ambientes virtuales) o si tenemos WSL 2, se tiene que especificar al momento de que se esté ejecutando el instalador.  

Seguir las instrucciones que aparezcan en el instalador y empezar la instalación. Cuando haya finalizado, dar clic a **Cerrar** para completar el proceso.  

Si la cuenta actual no es administrador, se tiene que agregar al usuario actual al grupo de **docker-users**, al terminar de agregarlo al grupo, salir y entrar de la cuenta para ver que los cambios han hecho efecto.
## Mac  
TODO: mostrar pasos de la instalación de Docker Desktop ...
## Linux 
TODO: mostrar pasos de la instalación de Docker Engine, considerar agregar docker al grupo de sudoers
### Ubuntu
TODO: usar apt get install
### Manjaro / Arch Linux
TODO: usar pacman -S docker
# Recursos
[Instalar Docker en Manjaro](https://linuxconfig.org/manjaro-linux-docker-installation)
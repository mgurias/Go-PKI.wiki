## Windows
Para Windows, Docker se puede correr de distintas maneras, una es configurar [WSL 2](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (Windows Subsystem Linux 2, que permite correr Linux dentro de Windows), para esto se necesita tener **Windows 10 Professional** y seguir las instrucciones de [Docker con WSL 2](https://docs.docker.com/docker-for-windows/wsl/).

También se puede instalar una maquina virtual con [VirtualBox](https://appuals.com/oracle-vm-vbox-w10/) y usar algún distro (recomendaría [Ubuntu](https://linuxhint.com/install_ubuntu_virtualbox_2004/)). Después de esto, seguir las instrucciones en el punto Linux.

Por último, se puede usar [Docker Desktop](https://linuxhint.com/install_ubuntu_virtualbox_2004/) para Windows, pero se estaría utilizando  PowerShell.  
## Mac  
Para Mac se tiene que instalar [Docker Desktop](https://docs.docker.com/docker-for-mac/install/).  
## Linux 
Se tiene que instalar [Docker Engine](https://docs.docker.com/engine/install/) y después [Docker Compose](https://docs.docker.com/compose/install/).
## Verificación
Abrir la terminal y correr el comando `$ docker info`, asegurarse de que muestre información y no algún mensaje de error.
### Nota  
Docker Desktop ya tiene incluido Docker Compose.
# Descargar
En la página oficial de Go (https://golang.org/dl/) en la sección de descarga, se encuentra soporte a distintos sistemas operativos (Windows, Mac, Linux, etc.), Descargar el archivo indicado para el sistema operativo que este usando.  
# Instalación
## Windows
1. Después de descargar el instalador para windows y seguir las instrucciones que aparezcan en el mismo, Go se instalará en la carpeta "Archivos de Programa" o "Archivos de Programa (x86)".  
2. Para comprobar la instalación de Go, se puede abrir el cmd (para abrirlo dar clic en el menu de Windows, buscar cmd y dar enter) y poner el siguiente comando.  
`$ go version`  
## Mac
1. Seguir las intrucciones del archivo pkg descargado, este paquete instala Go en /usr/local/go, también agrega la ruta de Go al $PATH, probablemente se necesite reiniciar la terminal.
2. Correr el siguiente comando y verificar que se imprima la versión de Go descargada.  
`$ go version`  
## Linux
1. Luego de terminar la descarga del archivo tar de la página de Go, abrir la terminal en el directorio en donde se descargo el archivo y correr el siguiente comando (como sudo o root).  
`$ rm -rf /usr/local/go && tar -C /usr/local -xzf go1.16.3.linux-amd64.tar.gz`  
**Este comando eliminará cualquier instalación previa de Go.**  
2. Hacer disponible el uso de go (agregar el path de donde se encuentra, a la variable de entorno $PATH).  
`$ export PATH=$PATH:/usr/local/go/bin`  
3. Verificar que el siguiente comando de la salida con la version descargada de Go (1.16.3).  
`$ go version`  
## Posibles problemas
Si su terminal no reconoce el comando `$ go version`, verificar que el path de donde se encuentre Go forme parte de la variable de entorno PATH.  
Para saber como definir el GOPATH, seguir las instrucciones de este [repositiorio](https://github.com/golang/go/wiki/SettingGOPATH).
# Fuentes
* Golang. (2021). Download and install. The Go Programming Language. https://golang.org/doc/install
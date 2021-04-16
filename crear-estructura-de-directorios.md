# En GNU/Linux
Verificar variable $GOPATH y $GOROOT
```
echo $GOPATH
/home/murias/go

echo $GOROOT
/usr/local/go

$GOROOT => Apunta al directorio de instalación del lenguaje go
$GOPATH => Apunta al directorio de trabajo personal y/o a las carpetas de proyectos
```
Crear directorio raiz para el proyecto Go-PKI
```
mkdir -p $GOPATH/src/github.com/mgurias

mgurias => Usuario de Github
```
Clonar repositorio Go-PKI
```
cd $GOPATH/src/github.com/mgurias
git clone https://github.com/mgurias/Go-PKI.git
cd Go-PKI
```
Inizializar la administración de módulos
```
go mod init Go-PKI

tree ../Go-PKI/
../Go-PKI/
└── go.mod

0 directories, 1 file

```

Crear directorio raiz para el proyecto Go-PKI
```

```

Crear directorio raiz para el proyecto Go-PKI
```

```

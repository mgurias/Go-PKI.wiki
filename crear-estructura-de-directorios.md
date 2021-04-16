# En GNU/Linux
Verificar variables de entorno $GOPATH y $GOROOT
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
Crear estructura de directorios dentro de Go-PKI
```
mkdir $GOPATH/src/github.com/mgurias/Go-PKI/database
mkdir $GOPATH/src/github.com/mgurias/Go-PKI/handlers
mkdir $GOPATH/src/github.com/mgurias/Go-PKI/jwt
mkdir $GOPATH/src/github.com/mgurias/Go-PKI/middlewares
mkdir $GOPATH/src/github.com/mgurias/Go-PKI/models
mkdir $GOPATH/src/github.com/mgurias/Go-PKI/routes
mkdir $GOPATH/src/github.com/mgurias/Go-PKI/uploads
mkdir $GOPATH/src/github.com/mgurias/Go-PKI/docs
mkdir $GOPATH/src/github.com/mgurias/Go-PKI/tmp

 tree ../Go-PKI/
../Go-PKI/
├── database
├── docs
├── go.mod
├── handlers
├── jwt
├── middlewares
├── models
├── routes
├── tmp
└── uploads

9 directories, 1 file
```
Crear y configurar archivo .gitignore
```
# Binaries for programs and plugins on Windows
*.exe
*.exe~
*.dll
*.so
*.dylib

# Test binary, built with `go test -c`
*.test

# Output of the go coverage tool, specifically when used with LiteIDE
*.out

# macOS
**/.DS_Store

# Dev build
build/
tmp/

# Test
*.out

# Environment variables
.env

```
Subir a github
```
git add .
git commit -m "First commit"
git branch --unset-upstream

git status
git branch -M main
git push -u origin main
git push -u origin main
```
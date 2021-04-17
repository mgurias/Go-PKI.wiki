# Crear y administrar las migraciones a mongodb
Instalar dependencias requeridas
```
```
Crear migración para inicializar el schema
```migrate create -ext sql -dir database/migration -seq init_schema
/Go-PKI/database/migration/000001_init_schema.up.sql
/Go-PKI/database/migration/000001_init_schema.down.sql
```
Editar archivos
```
/Go-PKI/database/migration/000001_init_schema.up.sql
db.Users.insert({
    "Nombre" : "Daniela", 
    "ApellidoPaterno” : “Santiesteban",
    "ApellidoMaterno" : "Meraz", 
    "Correo" : "nada@gmail.com”,
    “CURP" : "SAMD941212MSLRSD02", 
    "RFC" : "SADM9412125Z8"
    })



/Go-PKI/database/migration/000001_init_schema.down.sql
db.Users.drop()
```
Aplicar migraciones a la base de datos
```
migrate -path database/migrations -database "mongodb+srv://USER:PASSWORD@training.kloxk.mongodb.net/DATABASE?retryWrites=true&w=majority" -verbose up
migrate -path database/migrations -database "mongodb+srv://murias:pOE4APSA2I1SsVnY@training.kloxk.mongodb.net/twitter25?retryWrites=true&w=majority" force 1
migrate -path database/migrations -database "mongodb+srv://USER:PASSWORD@training.kloxk.mongodb.net/DATABASE?retryWrites=true&w=majority" -verbose down


```
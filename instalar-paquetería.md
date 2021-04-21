# Instalar paquetes para el proyecto Go-PKI
```
cd $GOPATH/src/github.com/mgurias/Go-PKI
go get go.mongodb.org/mongo-driver/mongo
go get github.com/gorilla/mux
go get github.com/rs/cors
go get github.com/joho/godotenv/autoload
go get github.com/alecthomas/template
go get github.com/aws/aws-sdk-go
go get github.com/dgrijalva/jwt-go
go get github.com/go-openapi/spec
go get github.com/go-openapi/swag
go get github.com/gorilla/mux
go get github.com/joho/godotenv
go get github.com/klauspost/compress
go get github.com/mailru/easyjson
go get github.com/rs/cors
go get github.com/swaggo/http-swagger
go get github.com/swaggo/swag
go get github.com/xakep666/mongo-migrate
go get github.com/youmark/pkcs8
go get go.mongodb.org/mongo-driver
go get golang.org/x/crypto
go get golang.org/x/net
go get golang.org/x/sync
go get golang.org/x/sys
go get golang.org/x/tools

go mod tidy -v
```
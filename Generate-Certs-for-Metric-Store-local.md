On metric-store-ci project look at those files 
* src/internal/testing/certificates.go
* src/internal/testing/bindata.go

Open certificates.go, here we have scripts that need to run but before that, we should remove certs files that are not going to remove.
We should install **go-bindata** package, which is getting file params and generating a go file from those. `brew install go-bindata` 

This generated file uses in Metric Store for setting unit tests.
Here also besides from metric-store certs and keys we should also generate localhost keys

     #localhost.key 
     openssl genrsa -out localhost.key 2048
     #localhost.csr
     openssl req -new -key localhost.key -out localhost.csr
     #localhost.crt 
     openssl x509 -req -in localhost.csr -CA metric-store-ca.crt -CAkey metric-store-ca.key -CAcreateserial -out localhost.crt -days 3652 -sha256 -extfile ../ssl.cnf
We should generate after because for generating localhost.crt we use metric-store-ca.crt and metric-store-ca.key 



go-bindata converts any file into manageable Go source code. It is useful for embedding binary data into a Go program. 
They are all embedded in a new Go source file, along with a table of contents and an Asset function, 
which allows quick access to the asset, based on its name.


    certificates.go func Cert(filename string) string {

    bindata.go func MustAsset(name string) []byte {

    scripts/generate-certs     
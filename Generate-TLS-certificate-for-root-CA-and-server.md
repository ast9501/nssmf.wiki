# Generate TLS certificate
## Generate Root CA
* Generate CA key
```
openssl genrsa -out rootCA.key 4096
```

* Create and self sign the Root Certificate
```
openssl req -x509 -new -nodes -key rootCA.key -sha256 -days 3650 -out rootCA.crt
```

## Generate Server cert
* Generate server key
```
openssl genrsa -out mydomain.com.key 2048
```

* Create server csr config
>One of the DNS at [alt_names] must be your FQDN name!
```
# host.cnf
[req]
distinguished_name = req_distinguished_name
req_extensions = req_ext
prompt = no

[req_distinguished_name]
C   = TW
ST  = Taiwan
L   = Hsinchu
O   = NYCU
OU  = winlab
CN  = nssmf.winlab.nycu

[req_ext]
subjectAltName = @alt_names

[alt_names]
IP.1 = 10.10.10.13
IP.2 = 10.10.10.14
IP.3 = 10.10.10.17
DNS.1 = nssmf.winlab.nycu
```

* Generate server csr
```
openssl req -new -key mydomain.com.key -out mydomain.com.csr -config host.cnf
```

* Generate server cert
```
openssl x509 -req -days 3650 -in mydomain.com.csr -CA <rootCA.crt> -CAkey <rootCA.key> -CAcreateserial -out mydomain.com.crt -extensions req_ext -extfile host.cnf
```

## Load server cert in golang-gin
for example:
```
router.RunTLS(":8000", "../config/certs-v2/nssmf.nycu.crt", "../config/certs-v2/nssmf.nycu.key")
```

## Client request for https
### Load rootCA for verification
>Require rootCA.crt
```
package main

import (
    "crypto/tls"
    "io/ioutil"
    "log"
    "net/http"
    "crypto/x509"
)

func main() {
    caCert, err := ioutil.ReadFile("rootCA.crt")
    if err != nil {
        log.Fatal(err)
    }
    caCertPool := x509.NewCertPool()
    caCertPool.AppendCertsFromPEM(caCert)

    client := &http.Client{
        Transport: &http.Transport{
            TLSClientConfig: &tls.Config{
                RootCAs:      caCertPool,
            },
        },
    }

    _, err = client.Get("https://nssmf.winlab.nycu:8000" + "/nssmf/v1/")
    if err != nil {
        panic(err)
    }
}
```
### Trust insecure cert
```
 package main

 import (
         "crypto/tls"
         "fmt"
         "io/ioutil"
         "net/http"
         "os"
 )

 func main() {
         transCfg := &http.Transport{
                 TLSClientConfig: &tls.Config{InsecureSkipVerify: true}, // ignore expired SSL certificates
         }
         client := &http.Client{Transport: transCfg}

         response, err := client.Get("https://192.168.0.166:8000/nssmf/v1/")

         if err != nil {
                 fmt.Println(err)
                 os.Exit(1)
         }

         defer response.Body.Close()

         htmlData, err := ioutil.ReadAll(response.Body)

         if err != nil {
                 fmt.Println(err)
                 os.Exit(1)
         }

         fmt.Println(os.Stdout, string(htmlData))

 }
```

## Support
https://www.golinuxcloud.com/openssl-subject-alternative-name/

https://gist.github.com/fntlnz/cf14feb5a46b2eda428e000157447309
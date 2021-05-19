# Simple Webapp
* sample-svc.yaml Contents
```
---  
services:  
        -   
                name: webapp
                port: 8888 
```

* sample_webapp.go Contents
```
package main

import (
	"io/ioutil"
	"log"
	"fmt"
	"net/http"
	"net"
	"context"
	"time"
	"github.com/gorilla/mux"
)


func main() {
    r := mux.NewRouter()
    r.HandleFunc("/", Index)
    log.Fatal(http.ListenAndServe(":8888", r))
}

func Index(w http.ResponseWriter, req *http.Request) {
	fmt.Fprint(w, "Hello from my sample_webapp\n")
	fmt.Println("Finding the location of DB service")
	r := &net.Resolver{
		PreferGo: true,
		Dial: func(ctx context.Context, network, address string) (net.Conn, error) {
			d := net.Dialer{
				Timeout: time.Millisecond * time.Duration(10000),
			}
			return d.DialContext(ctx, "udp", "127.0.0.1:443")
		},
	}
	ip, _ := r.LookupHost(context.Background(), "db.service")

	fmt.Println("Located DB Service at: ", ip[0])
	fmt.Println("Making request to DB service")

	resp, err := http.Get("http://"+ip[0]+"/outbound/webapp/service/db")
	if err != nil {
		log.Fatalln("Unable to get response")
	}
	body, err := ioutil.ReadAll(resp.Body)

	fmt.Println("Received: ", string(body))
}
```

***
***

# Simple DB to Respond to Webapp
* sample-svc.yaml Contents
```
---
services:
        -
                name: db
                port: 3306
```

* sample_db.go Contents
```
package main

import (
	"log"
	"fmt"
	"net/http"
	"github.com/gorilla/mux"
)


func main() {
    r := mux.NewRouter()
    r.HandleFunc("/", Index)
    log.Fatal(http.ListenAndServe(":3306", r))
}

func Index(w http.ResponseWriter, r *http.Request) {
	fmt.Fprint(w, "Hello from my sample_db\n")
}
```
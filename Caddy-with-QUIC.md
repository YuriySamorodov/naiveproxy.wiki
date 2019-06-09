The following describes how to build Caddy with forwardproxy and working QUIC support.

1. Get Go 1.12 or newer.

See https://github.com/golang/go/wiki/Ubuntu for instructions.

2. Create `caddy.go`:
```
package main

import (
	"github.com/mholt/caddy/caddy/caddymain"
	_ "github.com/caddyserver/forwardproxy"
)

func main() {
	caddymain.EnableTelemetry = false
	caddymain.Run()
}
```

3. Install dependencies
```
export GO111MODULE=on
go mod init caddy
go get github.com/mholt/caddy/caddy github.com/caddyserver/forwardproxy
```

4. Patch `~/go/pkg/mod/github.com/lucas-clemente/quic-go@v0.10.2/h2quic/request.go` so CONNECT method can work.
```diff
diff --git a/h2quic/request.go b/h2quic/request.go
index b27e37e2..0869b4dc 100644
--- a/h2quic/request.go
+++ b/h2quic/request.go
@@ -37,7 +37,7 @@ func requestFromHeaders(headers []hpack.HeaderField) (*http.Request, error) {
                httpHeaders.Set("Cookie", strings.Join(httpHeaders["Cookie"], "; "))
        }
 
-       if len(path) == 0 || len(authority) == 0 || len(method) == 0 {
+       if len(authority) == 0 || len(method) == 0 {
                return nil, errors.New(":path, :authority and :method must not be empty")
        }
 

```

5. Build
```
go build
sudo setcap cap_net_bind_service=+ep caddy
```

Now you can run Caddy as `./caddy -quic` for QUIC support.
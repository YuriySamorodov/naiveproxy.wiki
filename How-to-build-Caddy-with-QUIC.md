The following describes how to build Caddy with forwardproxy and working QUIC support.

1. Get dependencies.
```
apt install golang
go get github.com/mholt/caddy/caddy github.com/caddyserver/builds github.com/caddyserver/forwardproxy
```

2. Disable telemetry, import forwardproxy.
```
cd ~/go/src/github.com/mholt/caddy/caddy
sed -i 's/EnableTelemetry = true/EnableTelemetry = false/' caddymain/run.go
sed -i 's,^import,import _ "github.com/caddyserver/forwardproxy"\nimport,' main.go
```

3. Patch `~/go/src/github.com/mholt/caddy/vendor/github.com/lucas-clemente/quic-go/h2quic/request.go` so CONNECT method can work.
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

4. Build
```
go run build.go
sudo setcap 'cap_net_bind_service=+ep' caddy
```

Now you can run Caddy as `./caddy -quic` for QUIC support.
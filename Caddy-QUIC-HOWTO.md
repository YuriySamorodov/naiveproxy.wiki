Get dependencies.
```
apt-get install golang
go get github.com/mholt/caddy/caddy
go get github.com/caddyserver/builds
go get github.com/caddyserver/forwardproxy
```

Get some minor fix. Check https://github.com/mholt/caddy/issues/2346, skip if fixed.
```
# Replace ~/go with $GOPATH if you have it
cd ~/go/src/github.com/mholt/caddy/vendor/github.com/lucas-clemente
git clone -b gquic https://github.com/lucas-clemente/quic-go.git quic-go-upstream
mv quic-go-upstream/.git quic-go
cd quic-go
git checkout .
```

Turn off telemetry, and turn on forwardproxy.
```
cd ~/go/src/github.com/mholt/caddy/caddy
sed -i 's/EnableTelemetry = true/EnableTelemetry = false/' caddymain/run.go
sed -i 's,^import,import _ "github.com/caddyserver/forwardproxy"\nimport,' main.go
```

Patch `~/go/src/github.com/mholt/caddy/vendor/github.com/lucas-clemente/quic-go/h2quic/request.go` so CONNECT method can work.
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

Build
```
go run build.go
sudo setcap 'cap_net_bind_service=+ep' caddy
```

Add `Caddyfile` with the following
```
example.org, www.example.org
root /var/www/html
index index.html index.nginx-debian.html
forwardproxy {
  basicauth user pass
  hide_ip
  hide_via
  probe_resistance secret.localhost
}
```

Run
```
./caddy -quic
```

Verify
```
./naive --proxy=quic://user:pass@example.org --log &
curl -v --proxy socks5h://127.0.0.1 google.com
```
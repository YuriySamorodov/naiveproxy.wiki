The following describes how to use Caddy with forwardproxy and working QUIC support.

If you like old-school setup, see [HAProxy Setup](https://github.com/klzgrad/naiveproxy/wiki/HAProxy-Setup).

1. Get dependencies.
```
apt-get install golang
go get github.com/mholt/caddy/caddy github.com/caddyserver/builds github.com/caddyserver/forwardproxy
```

2. Get some QUIC fix. Check https://github.com/mholt/caddy/issues/2346, skip if fixed.
```
# Replace ~/go with $GOPATH if you have it
cd ~/go/src/github.com/mholt/caddy/vendor/github.com/lucas-clemente
git clone -b gquic https://github.com/lucas-clemente/quic-go.git quic-go-upstream
mv quic-go-upstream/.git quic-go
cd quic-go
git checkout .
```

3. Turn off telemetry, and turn on forwardproxy.
```
cd ~/go/src/github.com/mholt/caddy/caddy
sed -i 's/EnableTelemetry = true/EnableTelemetry = false/' caddymain/run.go
sed -i 's,^import,import _ "github.com/caddyserver/forwardproxy"\nimport,' main.go
```

4. Patch `~/go/src/github.com/mholt/caddy/vendor/github.com/lucas-clemente/quic-go/h2quic/request.go` so CONNECT method can work.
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
go run build.go
sudo setcap 'cap_net_bind_service=+ep' caddy
```

6. Add `Caddyfile` with the following
```
domain.example, www.domain.example
root /var/www/html
index index.html
forwardproxy {
  basicauth user pass
  hide_ip
  hide_via
  probe_resistance secret.localhost
  upstream http://127.0.0.1:8080
}
```

7. Run (input a valid email when prompted for Let's Encrypt)
```
./caddy -quic &
./naive --listen=http://127.0.0.1:8080 &
```

8. Verify
```
./naive --proxy=https://user:pass@domain.example &
curl -v --proxy socks5h://127.0.0.1 google.com
```
or
```
./naive --proxy=quic://user:pass@domain.example &
curl -v --proxy socks5h://127.0.0.1 google.com
```
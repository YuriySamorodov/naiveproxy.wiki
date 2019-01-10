This page discusses more in-depth usage after you finish reading https://github.com/klzgrad/naiveproxy/wiki/Linux-Quick-HOWTO.

## Build Naive client/server

* Prerequisites (Ubuntu):
  * python2, ninja-build (>= 1.7), pkg-config, libnss3-dev, libxml2, ccache (optional)

```
git clone -b 71.0.3578.98 --single-branch https://github.com/klzgrad/naiveproxy.git
cd naiveproxy
./get-clang.sh
./build.sh
```
The step of `get-clang.sh` may need `export ALL_PROXY=socks5h://127.0.0.1:1080` first so curl can download from Google's server.

The build takes a bit of CPU power, so you may want to build it locally instead of in KVM instances.

## Fast client

In client-less proxying Chrome incurs an extra 1RTT delay when setting up CONNECT tunnels.

To avoid this, run Naive client (SOCKS5 proxy on port 1080):
```
./out/Release/naive --proxy=https://name:pass@example.org --log
```
Verify it with `curl -v --proxy socks5h://127.0.0.1:1080 google.com`.

## Obfuscated tunnel

Without length padding it is trivial to detect HTTP/2 CONNECT tunnels by traffic analysis. To establish an obfuscated tunnel, both Naive client and Naive server are needed.

1. `scp ./out/Release/naive` to the server.

2. Use `ldd` to check any missing libraries. Usually you will need to install `libnss3`.

3. Run Naive server with padding (HTTP proxy on port 8080):
```
nohup ./naive --listen=http://127.0.0.1 --padding --log &
```

4. Rewire HAProxy to route padded traffic to Naive server:
```
userlist users
        user name insecure-password pass

userlist pad_users
        user name_pad insecure-password pass

frontend haproxy_tls
        # ...
        acl auth_ok http_auth(users)
        acl auth_ok_pad http_auth(pad_users)
        use_backend tinyproxy if auth_ok
        use_backend naive_pad if auth_ok_pad
        default_backend masquerade

backend tinyproxy
        reqidel ^proxy-authorization:
        server tinyproxy 127.0.0.1:8888

backend naive_pad
        server naive_pad 127.0.0.1:8080
```

5. Client-side, run Naive client with padding:
```
./out/Release/naive --proxy=https://name_pad:pass@example.org --padding --log
```

Note that this instance of Naive client uses a different username so HAProxy can know it sends padded traffic.
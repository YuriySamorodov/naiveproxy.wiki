## Configure certificates

Skip if you have Let's Encrypt certs already.

Use https://github.com/klzgrad/naiveproxy/blob/70.0.3538.110/make-test-certs.sh to generate `ca.pem`, `example.pem.rsa`, and `example.pem.ecdsa`.

Note: `example` is the domain name of the proxy server here.

Run `certutil -d "sql:$HOME/.pki/nssdb" -A -t C,, -n 'Test Root CA' -i ca.pem'` locally to trust the CA in Chrome. (If `certutil` is unavailable, `apt-get install libnss3-tools`.)

Copy `example.pem.{rsa,ecdsa}` to `/etc/haproxy/certs/` on server.

## Set up HAProxy

`apt-get install haproxy` on server. (Make sure it is 1.8.15+ or 1.9+.)

Append the following to `/etc/haproxy/haproxy.cfg`:

```
userlist users
        user user insecure-password pass

frontend haproxy_tls
        # From https://github.com/cloudflare/sslconfig
        bind :443 ssl crt /etc/haproxy/certs/ alpn h2,http/1.1 curves X25519:P-256:P-384:P-224:P-521 ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-CHACHA20-POLY1305:ECDHE+AES128:RSA+AES128:ECDHE+AES256:RSA+AES256:ECDHE+3DES:RSA+3DES
        option http-use-proxy-header
        acl auth_ok http_auth(users)
        acl login base_beg login.test
        http-request auth if login !auth_ok
        http-request redirect location https://google.com if login auth_ok
        use_backend proxy if auth_ok
        default_backend masquerade

backend proxy
        server proxy 127.0.0.1:8888

backend masquerade
        server nginx 127.0.0.1:80
```

Without credentials the proxy disguises as a regular HTTP server, which rejects proxy requests. If your browser doesn't starts with proxy credentials you can visit `https://login.test` to initialize (`user` and `pass`), after which proxy requests will function as normal. (`http://login.test` doesn't work!)

`login.test` should be changed to something hard to guess, e.g. `login-<random-digits>.test`, and bookmarked.

Nginx on port 80 is not required, but it's ok to have it.

## Set up a forward proxy

`apt-get install tinyproxy`. (You can use Squid too, but we don't need caching here.)

Edit `/etc/tinyproxy/tinyproxy.conf`:
```
User tinyproxy
Group tinyproxy
PidFile "/run/tinyproxy/tinyproxy.pid"
MaxClients 100
MinSpareServers 5
MaxSpareServers 20
StartServers 10
Port 8888

Listen 127.0.0.1
LogFile "/dev/null"
DisableViaHeader Yes
```

## Set up Chrome proxying

With command line argument `--proxy-server=https://example` or PAC rule `HTTPS example` or dedicated proxy switchers.

Also, check https://github.com/klzgrad/naiveproxy/wiki/Parameter-Tuning.

This quick setup is client-less and probing-proof, but it is prone to basic traffic analysis.
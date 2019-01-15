## Set up HAProxy

`apt-get install haproxy` on server. (Make sure it is 1.8.15+ or 1.9+.)

Append the following to `/etc/haproxy/haproxy.cfg`:

```
userlist users
        user name insecure-password pass

frontend haproxy_tls
        bind :443 ssl crt /etc/haproxy/certs/ alpn h2,http/1.1 curves X25519:P-256:P-384:P-224:P-521 ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-CHACHA20-POLY1305:ECDHE+AES128:RSA+AES128:ECDHE+AES256:RSA+AES256:ECDHE+3DES:RSA+3DES
        option http-use-proxy-header
        acl login base_dom login-key.test
        acl auth_ok http_auth(users)
        http-request auth if login !auth_ok
        http-request redirect location https://google.com if login auth_ok
        use_backend proxy if auth_ok
        default_backend masquerade

backend proxy
        server proxy 127.0.0.1:8888

backend masquerade
        server nginx 127.0.0.1:80
```

This config uses https://github.com/cloudflare/sslconfig for a standard cipher list.

Without credentials the proxy disguises as a regular HTTP server, rejecting proxy requests.

If your browser can't preset credentials, visit `https://login-key.test` to login with `name` and `pass`. (`http://login-key.test` doesn't work!)

`name`, `pass`, and `login-key.test` should be changed to something hard to guess, e.g. `login-<random-digits>.test`.

Nginx on port 80 is needed for Let's Encrypt below.

### Android Wifi proxy support

HTTPS proxying on Android needs a URL for a PAC file. Add the following to the top of `frontend haproxy_tls` section:

```
        acl pac path /proxy-key.pac
        errorfile 200 /etc/haproxy/errors/proxy.pac.http
        http-request deny deny_status 200 if pac
```

`proxy-key.pac` should be changed to something hard to guess.

The content of `/etc/haproxy/errors/proxy.pac.http` should look like (double new lines at the end):
```
HTTP/1.0 200 OK
Cache-Control: no-cache
Connection: close
Content-Type: text/plain

function FindProxyForURL(url, host) {
  if (shExpMatch(host, "localhost")) return "DIRECT";
  if (shExpMatch(host, "192.168.*")) return "DIRECT";
  if (shExpMatch(host, "127.0.*")) return "DIRECT";
  return "HTTPS example.org";
}

```

## Configure Let's Encrypt

As root, install acme.sh:
```
git clone https://github.com/Neilpang/acme.sh.git
cd ./acme.sh
./acme.sh --install
. ~/.bashrc
```

Issue ECC and RSA certificates for example.org (assuming an HTTP server running at `/var/www/html`):
```
site=example.org
acme.sh -k ec-256 -d $site -d www.$site --issue -w /var/www/html
acme.sh -k 2048 -d $site -d www.$site --issue -w /var/www/html
```

Install in bundled format as required by HAProxy for supporting dual certificates:
```
mkdir -p /etc/haproxy/certs
acme.sh --install-cert --ecc -d $site --key-file /tmp/$site.key --fullchain-file /tmp/$site.crt --reloadcmd "cat /tmp/$site.* >/etc/haproxy/certs/$site.pem.ecdsa; rm /tmp/$site.*; service haproxy restart"
acme.sh --install-cert -d $site --key-file /tmp/$site.key --fullchain-file /tmp/$site.crt --reloadcmd "cat /tmp/$site.* >/etc/haproxy/certs/$site.pem.rsa; rm /tmp/$site.*; service haproxy restart"
```

Here acme.sh also installs a crontab for certificate renewal.

## Set up a forward proxy

`apt-get install tinyproxy`.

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

With command line argument `--proxy-server=https://example.org` or set PAC URL to https://example.org/proxy-key.pac or dedicated proxy switchers.

Also, check https://github.com/klzgrad/naiveproxy/wiki/Parameter-Tuning.

Also, consider deploying a caching DNS server so save DNS resolution time.

This quick setup is client-less and probing-proof, but it is prone to basic traffic analysis.
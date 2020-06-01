# How to create a simple HTTP/2 proxy real quick

## Download Caddy v1

```
curl -OJ 'https://caddyserver.com/download/linux/amd64?plugins=http.forwardproxy&license=personal'
tar xf ./caddy_*.tar.gz
sudo setcap cap_net_bind_service=+ep caddy
```
See https://caddyserver.com/download for detail.

## `vim Caddyfile`
```
domain.example
tls myemail@example.com
forwardproxy {
  basicauth username password
  hide_ip
  hide_via
  probe_resistance secret.localhost
}
```
Let's Encrypt needs `tls myemail@example.com`.


## Run Caddy

```
nohup ./caddy &
```

## Use the proxy

Set `HTTPS domain.example:443` as the proxy in your browser. If the password can't be saved in configuration, visiting `secret.localhost` will ask for the password.

Done!!!
# How to create a simple HTTP/2 proxy real quick

## Download Caddy

```
curl -OJ 'https://caddyserver.com/download/linux/amd64?plugins=http.forwardproxy&license=personal&telemetry=off'
tar xf ./caddy_*.tar.gz
sudo setcap cap_net_bind_service=+ep caddy
```
See https://caddyserver.com/download for detail.

## `vim Caddyfile`
```
domain.example
forwardproxy {
  basicauth user pass
  hide_ip
  hide_via
  probe_resistance secret.localhost
}
```
Replace `domain.example` with your domain name. Replace `user pass` and `secret` with hard to guess values.

## Run Caddy

```
./caddy
```
Provide a valid email when asked for registering Let's Encrypt certificates. 

## Set up the proxy

Set `HTTPS domain.example:443` as the proxy in your browser. If the password can't be preset for the proxy, visit `secret.localhost` which will prompt for the password.

Done!!!
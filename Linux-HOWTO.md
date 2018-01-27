## Build prerequisites (Ubuntu 16.04 LTS xenial)

* python2, clang (>= 5.0), llvm (>= 5.0), lld (>= 5.0), ninja-build (>= 7.0), pkg-config, libnss3-dev, libevent-dev

To get clang 5.0+, see https://apt.llvm.org. Or pull new LLVM packages from later Ubuntu releases like this:
```
/etc/apt/sources.list.d/bionic.list:
deb http://cn.archive.ubuntu.com/ubuntu/ bionic main restricted universe multiverse

/etc/apt/preferences.d/bionic:
Package: *
Pin: release n=bionic
Pin-Priority: 50
```

## Build steps

Manually download https://commondatastorage.googleapis.com/chromium-browser-official/chromium-63.0.3239.132.tar.xz (probably via a proxy) and extract it as `$PATH/chromium-63.0.3239.132` (`$PATH` being anywhere). This tarball contains required git submodules not included in the git repository.

Then:
```
git clone https://github.com/trojan-gfw/trojan-chromium.git
cd trojan-chromium
git checkout 63.0.3239.132
cp -rn $PATH/chromium-63.0.3239.132/* .
./build.sh
```

## Test steps

### Acquire a domain name

Point the domain's A record to your server.

### Acquire Let's Encrypt test certificates

Stop servers on port 80 before this. DO NOT follow this literally. Just examples.
```
git clone https://github.com/Neilpang/acme.sh.git
cd acme.sh/
./acme.sh --install
domain=example.website
sudo ~/.acme.sh/acme.sh --test --standalone -k ec-256 -d $domain --issue -f
sudo ~/.acme.sh/acme.sh --test --standalone -k 2048 -d $domain --issue -f
sudo ~/.acme.sh/acme.sh --ecc -d $domain --install-cert --key-file $domain.key.ecdsa --fullchain-file $domain.crt.ecdsa --ca-file $domain.ca.ecdsa
cat $domain.{crt,key}.ecdsa >$domain.pem.ecdsa
sudo ~/.acme.sh/acme.sh -d $domain --install-cert --key-file $domain.key.rsa --fullchain-file $domain.crt.rsa --ca-file $domain.ca.rsa
cat $domain.{crt,key}.rsa >$domain.pem.rsa
```
Then copy `$domain.ca.ecdsa` to your local machine and import it to Chromium (chrome://settings/certificates, Authorities, Import).

### Fabricate a pair of user name and password

I'll provide an example: `AzureDiamond:hunter2`.

### Set up your servers.

On your remote server, set up Squid (4.x), HAProxy (1.8+), Nginx.

(Unfortunately right now you need to build HAProxy 1.8.3 with a patch. See https://github.com/trojan-gfw/trojan-chromium/wiki/HAProxy-1.8-HTTP-2-bugs.)

* /etc/squid/squid.conf:

```
http_port 127.0.0.1:3128
http_access allow localhost
http_access deny all

cache deny all
cache_dir null /tmp
cache_log /dev/null
access_log /dev/null

forwarded_for delete
via off
httpd_suppress_version_string on
visible_hostname localhost
pinger_enable off
dns_v4_first on
```
* /etc/nginx/nginx.conf: Add `server_tokens off;` in the `http` section.
* /etc/nginx/sites-enabled/default: Listen on `127.0.0.1:8080` only.
* /etc/haproxy/haproxy.cfg:
```
frontend haproxy_plaintext
	bind :80
	redirect scheme https code 301

frontend haproxy_tls
	# From https://github.com/cloudflare/sslconfig
	# OpenSSL (1.1.0) doesn't have equal-preference cipher syntax but it has SSL_OP_PRIORITIZE_CHACHA. 
	bind :443 ssl crt /etc/haproxy/certs/ alpn h2,http/1.1 curves X25519:P-256:P-384:P-224:P-521 ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-CHACHA20-POLY1305:ECDHE+AES128:RSA+AES128:ECDHE+AES256:RSA+AES256:ECDHE+3DES:RSA+3DES
	acl http_2 fc_http_major eq 2
	acl auth_ok hdr(proxy-authorization) -f /etc/haproxy/passwd
	use_backend proxy if auth_ok http_2
	acl user_agent_ok hdr(user-agent) test
	use_backend proxy if user_agent_ok http_2
	default_backend masquerade

backend proxy
	http-request del-header proxy-authorization
	# Converts h2 requests to absolute-form for h1 proxies per RFC 7230 5.3.2.
	http-request set-path http://%[hdr(host)]%[path] if !METH_CONNECT !METH_OPTIONS
	server squid 127.0.0.1:3128

backend masquerade
	server nginx 127.0.0.1:8080
```

Then `chromium --temp-profile --proxy-server=https://$domain --user-agent=test http://google.com/robots.txt` should work.

### Acquire LE production certificates

* Do as above, but without `--test`.

### Set up the servers with production parameters

* Move `$domain.pem.{ecdsa,rsa}` to `/etc/haproxy/certs`.
* Remove the two lines from haproxy.cfg: `acl user_agent_ok hdr(user-agent) test`, `use_backend proxy if user_agent_ok http_2`.
* `echo Basic $(printf AzureDiamond:hunter2 | base64) > /etc/haproxy/passwd`.

(Also remember to remove just imported fake CA from your Chromium.)

### Run Trojan client

```
./out/Release/trojan_client --addr=127.0.0.1 --port=1080 --proxy=https://AzureDiamond:hunter2@$domain --log
```

Now `curl -v --proxy socks5h://127.0.0.1:1080 google.com` should work.

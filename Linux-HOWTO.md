## Build prerequisites (Ubuntu 16.04 LTS xenial)

* python2, clang (>= 5.0), llvm (>= 5.0), lld (>= 5.0), ninja-build (>= 7.0), pkg-config, libnss3-dev, libevent-dev, libnss3-tools

To get clang 5.0+, see https://apt.llvm.org. Or pull new LLVM packages from later Ubuntu releases like this:
```
/etc/apt/sources.list.d/bionic.list:
deb http://cn.archive.ubuntu.com/ubuntu/ bionic main restricted universe multiverse

/etc/apt/preferences.d/bionic:
Package: *
Pin: release n=bionic
Pin-Priority: 50
```

## Build

```
git clone https://github.com/klzgrad/naiveproxy.git
cd naiveproxy
git checkout 63.0.3239.132
./build.sh
./make-test-certs.sh
```

## Install

On your remote server, set up Squid (4.x), HAProxy (1.8+).

(Unfortunately right now you need to build HAProxy 1.8.3 with a patch. See https://github.com/klzgrad/naiveproxy/wiki/HAProxy-1.8-HTTP-2-bugs.)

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
pinger_enable off
dns_v4_first on
```
* /etc/haproxy/haproxy.cfg:
```
frontend haproxy_tls
	# From https://github.com/cloudflare/sslconfig
	bind :443 ssl crt /etc/haproxy/certs/ alpn h2,http/1.1 curves X25519:P-256:P-384:P-224:P-521 ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-CHACHA20-POLY1305:ECDHE+AES128:RSA+AES128:ECDHE+AES256:RSA+AES256:ECDHE+3DES:RSA+3DES
	acl http_2 fc_http_major eq 2
	acl auth_ok hdr(proxy-authorization) -f /etc/haproxy/passwd
	use_backend proxy if auth_ok http_2
	default_backend masquerade

backend proxy
	http-request del-header proxy-authorization
	server squid 127.0.0.1:3128

backend masquerade
	server nginx 127.0.0.1:80
```
* Trust the test CA: `certutil -d "sql:$HOME/.pki/nssdb" -A -t C,, -n 'Test Root CA' -i ca.pem`
* Move `example.pem.{ecdsa,rsa}` to `/etc/haproxy/certs`.
* `echo Basic $(printf AzureDiamond:hunter2 | base64) > /etc/haproxy/passwd`.

## Run

```
./out/Release/naive_client --proxy=https://AzureDiamond:hunter2@<server_ip> --log
```

Now `curl -v --proxy socks5h://127.0.0.1:1080 google.com` should work.

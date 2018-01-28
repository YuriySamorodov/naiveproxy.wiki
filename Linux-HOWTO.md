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
```

## Configure certificates

On your local machine (in the git repository)
```
./make-test-certs.sh
# Trust the test CA
certutil -d "sql:$HOME/.pki/nssdb" -A -t C,, -n 'Test Root CA' -i ca.pem
scp example.pem.* <server_ip>:/tmp
ssh <server_ip>
sudo mkdir -p /etc/haproxy/certs
sudo mv /tmp/example.pem.* /etc/haproxy/certs
```

## Set up remote servers

On your remote machine, install Squid (4.x), HAProxy (1.8+).

(Unfortunately right now you need to build HAProxy 1.8.3 with a patch. See https://github.com/klzgrad/naiveproxy/wiki/HAProxy-1.8-HTTP-2-bugs.)

* Use the following as `/etc/squid/squid.conf`:
```
http_port 127.0.0.1:3128
http_access allow localhost
cache deny all
cache_dir null /tmp
cache_log /dev/null
access_log /dev/null
pinger_enable off
dns_v4_first on
```
* Append the following to `/etc/haproxy/haproxy.cfg`:
```
frontend haproxy_tls
	# From https://github.com/cloudflare/sslconfig
	bind :443 ssl crt /etc/haproxy/certs/ alpn h2,http/1.1 curves X25519:P-256:P-384:P-224:P-521 ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-CHACHA20-POLY1305:ECDHE+AES128:RSA+AES128:ECDHE+AES256:RSA+AES256:ECDHE+3DES:RSA+3DES
	acl auth_ok hdr(proxy-authorization),bytes(6),b64dec -m str AzureDiamond:hunter2
	use_backend proxy if auth_ok
	default_backend masquerade

backend proxy
	server squid 127.0.0.1:3128

backend masquerade
	server nginx 127.0.0.1:80
```

Restart the servers.

## Run

```
./out/Release/naive_client --proxy=https://AzureDiamond:hunter2@<server_ip> --log
```

Now `curl -v --proxy socks5h://127.0.0.1:1080 google.com` should work.

### Acquire a domain name

Point the domain's A record to your server.

### Acquire Let's Encrypt test certificates

Stop servers on port 80 first.

DO NOT copy paste this literally - you need to handle possible errors.
```
git clone https://github.com/Neilpang/acme.sh.git
cd acme.sh/
./acme.sh --install
domain=example.website
sudo ~/.acme.sh/acme.sh --standalone -k ec-256 -d $domain --issue
sudo ~/.acme.sh/acme.sh --standalone -k 2048 -d $domain --issue
sudo ~/.acme.sh/acme.sh --ecc -d $domain --install-cert --key-file $domain.key.ecdsa --fullchain-file $domain.crt.ecdsa
sudo ~/.acme.sh/acme.sh -d $domain --install-cert --key-file $domain.key.rsa --fullchain-file $domain.crt.rsa
cat $domain.{crt,key}.ecdsa >$domain.pem.ecdsa
cat $domain.{crt,key}.rsa >$domain.pem.rsa
sudo mkdir -p /etc/haproxy/certs
sudo mv $domain.pem.* /etc/haproxy/certs
```
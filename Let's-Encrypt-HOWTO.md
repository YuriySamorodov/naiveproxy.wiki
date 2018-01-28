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

### Acquire LE production certificates

* Do as above, but without `--test`.


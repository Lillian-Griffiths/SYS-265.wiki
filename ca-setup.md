web server:

openssl genrsa -out websrv.key 2048

openssl rq -new -key websrv.key -out websrv.csr

scp websrv.csr to ca

CA:
openssl genrsa -out cakey.pem 4096

openssl req -x509 -new -nodes -key cakey.pem -sha256 -days 365 -out cacert.pem

openssl x509 -req -n websrv.csr -CA cacert.pem -CAkey cakey.pem -CAcreateserial -out websrv.crt -days 365 -sha256

scp cert to web server

install mod_ssl
move cert to /etc/pki/tls/certs
move private key to /etc/pki/tls/private

chmod and chown

edit etc httpd conf.d ssl.conf

allow firewall
restart

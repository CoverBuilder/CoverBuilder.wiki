
    openssl req -x509 -newkey rsa:4096 -keyout cb_key.pem -out cb_cert.pem -days 365 -nodes &&
    openssl pkcs12 -export -out ExchangeCert.p12 -inkey cb_key.pem -in cb_cert.pem && rm -rf cb_key.pem cb_cert.pem
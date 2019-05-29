Commands for exporting the certchain from letsencrypt and import to keystore:

1: ```sudo keytool -delete -alias jetty -keystore mom.XRX/localhost/tools/jetty/etc/KeyStore.jks```

2: ```sudo openssl pkcs12 -export -out keystore.pkcs12 -in /etc/letsencrypt/live/monasterium.net/fullchain.pem -inkey /etc/letsencrypt/live/monasterium.net/privkey.pem```

3: ```sudo keytool -importkeystore -srckeystore keystore.pkcs12 -srcstoretype PKCS12 -destkeystore mom.XRX/localhost/tools/jetty/etc/KeyStore.jks```

Keystorepassword: Standardadminpassword

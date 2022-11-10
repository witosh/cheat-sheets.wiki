# Create self-signed certificate
If you only need to configure HTTPS to test your application, you can generate a self-signed certificate using a tool like OpenSSL. Let’s generate our self-signed certificate and then configure it in the project:
```
openssl req -newkey rsa:2048 -x509 -keyout key.pem -out cert.pem -days 365
```
The command outputs two files: **key.pem (the private key)** and **cert.pem (a public certificate)**. We’ll use these files further to generate our self-signed certificate for enabling HTTPS. In most cases, the certificate is the Public Key Cryptography Standards #12 (PKCS12).
```
openssl pkcs12 -export -in cert.pem -inkey key.pem -out certificate.p12 -name "certificate"
```
Finally, having the self-signed certificate, you can configure HTTPS for your endpoints. Copy the certificate.p12 file into the resources folder of the Spring Boot project and add the following lines to your application.properties file:
```
server.ssl.key-store-type=PKCS12
server.ssl.key-store=classpath:certificate.p12
server.ssl.key-store-password=12345
```

# JSON Web Token Toolkit
Lets you read the content of a full JWT (not just individual sections), scan for weaknesses, test for known exploits, modify the content and resign the token if you know the secret
[jwt_tool_github](https://github.com/ticarpi/jwt_tool)

# What is a jwt Json Web Token
[what is a jwt json web token](https://zerodayhacker.com/what-is-a-jwt-json-web-token/)

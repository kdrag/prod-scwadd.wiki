SMD Data access requires a cyber-secure mutually authenticated TLS connection.

## Illustration of the TLS1.2 handshake

A mutually authenticated TLS1.2 connection is required to interact with SMD whenever exchanging data. In order to illustrate the basic requirements, the following cURL command example shows the type of handshake that happens at the transport layer on every HTTPS request made from a client application (e.g. SCWADD) to a SMD API.

curl -v –cert /someDirectory/cert.pem –key /someDirectory/key.pem POST -u “{client_id}:{client_secret}” -d “grant_type=client_credentials” “https://api.pge.com/datacustodian/oauth/v2/token”

* Rebuilt URL to: POST/
* …{abridged}…
* Trying {ip1}.{ip2}.{ip3}.{ip4}…
* TCP_NODELAY set
* Connected to api.pge.com (131.89.128.137) port 443 (#1)
* ALPN, offering h2
* ALPN, offering http/1.1
* Cipher selection: ALL:!EXPORT:!EXPORT40:!EXPORT56:!aNULL:!LOW:!RC4:@STRENGTH
* successfully set certificate verify locations:
* CAfile: /etc/ssl/cert.pem
* CApath: none
* TLSv1.2 (OUT), TLS handshake, Client hello (1):
* TLSv1.2 (IN), TLS handshake, Server hello (2):
* TLSv1.2 (IN), TLS handshake, Certificate (11):
* TLSv1.2 (IN), TLS handshake, Server key exchange (12):
* TLSv1.2 (IN), TLS handshake, Request CERT (13):
* TLSv1.2 (IN), TLS handshake, Server finished (14):
* TLSv1.2 (OUT), TLS handshake, Certificate (11):
* TLSv1.2 (OUT), TLS handshake, Client key exchange (16):
* TLSv1.2 (OUT), TLS handshake, CERT verify (15):
* TLSv1.2 (OUT), TLS change cipher, Client hello (1):
* TLSv1.2 (OUT), TLS handshake, Finished (20):
* TLSv1.2 (IN), TLS change cipher, Client hello (1):
* TLSv1.2 (IN), TLS handshake, Finished (20):
* SSL connection using TLSv1.2 / ECDHE-RSA-AES256-GCM-SHA384
* ALPN, server did not agree to a protocol
* Server certificate:
* subject: C=US; ST=California; L=San Francisco; O=Pacific Gas and Electric Company; CN=api.pge.com
* start date: Nov 17 16:09:45 2021 GMT
* expire date: Nov 27 16:09:44 2022 GMT
* subjectAltName: host “api.pge.com” matched cert’s “api.pge.com”
* issuer: C=US; O=Entrust, Inc.; OU=See www.entrust.net/legal-terms; OU=(c) 2012 Entrust, Inc. – for authorized use only; CN=Entrust * Certification Authority – L1K
* SSL certificate verify ok.
* Server auth using Basic with user ‘{client_id}’
* POST /datacustodian/oauth/v2/token HTTP/1.1
* Host: api.pge.com
* Authorization: Basic {encode64’d client_id:client_secret key value pair}
* User-Agent: curl/7.54.0
* Accept: /
* Content-Length: 29
* Content-Type: application/x-www-form-urlencoded

* upload completely sent off: 29 out of 29 bytes
----
  HTTP/1.1 200 OK

  Pragma: no-cache

  Cache-Control: no-store

  X-Transaction-ID: 0000017d4a9e0189-c3305fa

  X-Tracking-ID:

  Content-Type: application/json;charset=UTF-8

  Content-Length: 136

  Date: Sat, 05 Mar 2022 22:46:58 GMT

  Server: CA-API-Gateway/9.0
 
 {

 “client_access_token”:”5fdaef22-32f3-475e-ab31-53e1b11f841d”,

 “token_type”:”Bearer”,

 “expires_in”:3600,

 “scope”:”5+6+7″


* Connection #1 to host api.pge.com left intact

 }

----

Integral to the above handshake is the need to have in possession, a client side digital SSL certificate.

## Obtaining and Using Client Side SSL Certificate

SMD requires that the token endpoint and all data access API endpoint transactions be secured using a mutually authenticated connection using TLS1.2. This means that client applications, including SCWADD, is required to get and use SSL certificates.

Typically upon each HTTP method, the client side certificate needs to employed to successfully complete the required TLS1.2 handshake. Therefore in order to run a client application such as SCWADD, SSL certificate files are required.

In particular third parties using client application/SCWADD will need to be in possession of the private key and the certificate file. These two files can be held in various file formats.


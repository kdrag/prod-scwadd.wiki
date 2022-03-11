After a customer permits a third party to access its data held at PG&E the third party is enabled to pull data from SMD in a secure way. The method uses “TLS” – Transport Layer Security, and in particular TLS version 1.2.

## Transport Layer Security (TLS)

Once a successful handshake is completed between the client application and SMD, i.e. SCWADD and SMD, any interaction using the opened TCP connection is secured by a server-client pair of certificates and encryption. This prevents any eavesdropping along the any relays of the data through the Internet.
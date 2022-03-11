SCWADD is a client application to a PG&E SMD server. As a client, SCWADD is an application based on the NodeJS framework, thus runs a server-side Javascript code. The ExpressJS application framework is further employed, along with Axios library to request and respond with HTTP methods.

In general SMD expects a client application to be in constant communication, as SMD assumes that both synchronous and asynchronous requests can come from client applications, as well as SMD be able to send POST notifications on demand basis.

Thus in general it makes sense to run SCWADD on a constantly available environment, i.e. over some virtual server on cloud infrastructure. As such, SCWADD code base on Github assumes that SCWADD will be deployed on Amazon AWS, EC2 instance.
*Logging out*

It is auto suggestive, so it invalidates the 'clkioLoginCode' received earlier on the login.

*Note:* This service is for logged users, so *clkioLoginCode* has to be properly provided.

<pre>
GET http://rest.clkio.com/clkio-rest/logout HTTP/1.1
Accept: application/json
clkioLoginCode: $2a$10$mwyKcKsBvr646FlicC824.nZwC.WwV8qpGv8q.wg2PYGYtQ4jd9g6
Host: rest.clkio.com
</pre>
*reasons* is a resource for domain information intended for filling days on timecard with proper hours but not as punch clock records, but records like;
- day not worked because of a illness.
- an external service which didn't allow to punch clock.
- vacation, once the application doesn't manipulate it.
- etc;

*Notes:*
- The 'reasons' resources are immediately under *./profiles/.* resource, so note the required *profileId* supplied.
- All of the exposed services below regarding *./reasons/.* are for logged users, so *clkioLoginCode* has to be properly provided.

***

*Listing reasons records*

<pre>
GET http://rest.clkio.com/profiles/59/reasons HTTP/1.1
Accept: application/json
clkioLoginCode: $2a$10$GqsvQe6593txGCL3Y2AxHuxG.1Sq10OTGF3v5zT2dT27911CNOT7i
Host: rest.clkio.com
</pre>

***

*Inserting a new reason record*

<pre>
POST http://rest.clkio.com/profiles/59/reasons HTTP/1.1
Content-Type: application/json
Accept: application/json
clkioLoginCode: $2a$10$GqsvQe6593txGCL3Y2AxHuxG.1Sq10OTGF3v5zT2dT27911CNOT7i
Host: rest.clkio.com

{
	"reason":"VACATION"
}
</pre>

***

*Updating a reason record*

<pre>
PUT http://rest.clkio.com/profiles/59/reasons/5 HTTP/1.1
Content-Type: application/json
Accept: application/json
clkioLoginCode: $2a$10$GqsvQe6593txGCL3Y2AxHuxG.1Sq10OTGF3v5zT2dT27911CNOT7i
Host: rest.clkio.com

{
	"reason":"WENT TO THE DOCTOR"
}
</pre>

***

*Deleting a reason record*

<pre>
DELETE http://rest.clkio.com/profiles/59/reasons/5 HTTP/1.1
Content-Type: application/json
Accept: application/json
clkioLoginCode: $2a$10$GqsvQe6593txGCL3Y2AxHuxG.1Sq10OTGF3v5zT2dT27911CNOT7i
Host: rest.clkio.com
</pre>
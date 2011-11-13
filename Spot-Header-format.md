## Header format

### Subject

`Subject: [Title] | [Tag]`<br>

Note: `TAG` is optional.<br><br>
Example: `Subject: Ubuntu 9.40 | LinuxStuff`<br>
___
### From

`From: [Nickname] <[USER-MODULUS].[USER-SIGNATURE]@[CAT][KEY-ID][SUBCATS].[SIZE].[DEPRECATED].[DATE].[CUSTOM-ID].[CUSTOM-VALUE].[SERVER-SIGNATURE]>`<br>

For `KEY-ID` see [[Public Keys]]<br>
For `SUBCATS` see [[Category Codes]]<br>
For `CUSTOM-ID` see [[Extension Codes]]<br>

Example:<br> `From: Teemong <uoxCwiw0BolNvpf0uK-sNT-sPkASivVYmINaC-scv8gQRG5vfYOz4Sz3mV.gcffOhouZy5vHnzoGI5e8X2D3Dlls2PIzYrz9KRyVmDxAXLHw@47a03b03c00c11d20.4109345074.10.1390325415.1.NL.sukBBfVNyljvXc7DSdmtzurDj2XouObDtX24O0o>`<br>
___
### X-XML

`X-XML: [XML]` <br>
`X-XML-Signature: [XML-Signature]`<br>

For `XML` see [[Spot XML Format]]<br>

Example:<br>

`X-XML: <Spotnet><Posting><Key>7</Key><Created>1390325415</Created><Poster>Teemong</Poster><Tag>LinuxStuff</Tag><Title>Ubuntu 9.40</Title><Description>Desc</Description><Website>http://www.ubuntu.org/</Website><Image Width='300' Height='300'><Segment>CFjxzDs72OhuOUaTgAjon6@spot.net</Segment></Image><Size>4109345074</Size><Category>04<Sub>04a03</Sub><Sub>04b03</Sub><Sub>04c00</Sub><Sub>04c11</Sub><Sub>04d20</Sub></Category><NZB><Segment>Pb3SJx8hbGko0NOUaTgA@spot.net</Segment></NZB></Posting></Spotnet>`<br>
`X-XML-Signature: Xn0sa-pZ3lzY388UyJ0xF4GRHbAnuSjT8rIyTCqc0sS9-smtsBrC7`<br>

___
### X-User

`X-User-Key: [User-Key]`<br>
`X-User-Avatar: [Gravatar-MD5]`<br>
`X-User-Signature: [User-Signature]`<br>

Example:<br>

`X-User-Key: <RSAKeyValue><Modulus>uoxCwiw0BolNvpf0uK/NT/PkASivVYmINaC/cv8gQRG5vfYOz4Sz3mV</Modulus><Exponent>AQAB</Exponent></RSAKeyValue>`<br>
`X-User-Avatar: 3b16b9921c1b32f19064d06f78f74978`<br>
`X-User-Signature: gcffOhouZy5vHnzoGI5e8X2D3Dlls2PIzYrz9KRyVmDxAXLHw`<br>

___
### Message-ID

Todo...

# Security

The service can only be accessed through an TLS (1.1 or newer) connection. This protects the access information and payload from theft or tampering.  
It's recommended to verify the TLS's certificate validity to avoid a "man-in-the-middle" attack.

# Authorization

Authorization for the service is achieved by standard HTTP Basic Authentication.

For details read up on the [HTTP specification](http://www.w3.org/Protocols/HTTP/1.0/spec.html#BasicAA) or [Wikipedia article](http://en.wikipedia.org/wiki/Basic_access_authentication).

## Registration

To gain access to the service register at [https://www.worlddancesport.org/Account/Register](https://www.worlddancesport.org/Account/Register) and submit a request for access to [webmaster@wdsf.org](mailto:webmaster@wdsf.org) provising the name/surname and email address used when registering. **DO NOT** send then password.

The username and password provided during the registration are used for the HTTP Basic Authentication.
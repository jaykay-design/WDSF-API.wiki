

# General

## Uri

The service uses [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer) ([more](http://www.infoq.com/articles/subbu-allamaraju-rest)) as architecture. It can be accesses with a web browser (read only, maximum of 100 list items) or by an API consumer (read/write).

The current version of the API is 1 thus the root API uri is [https://services.worlddancesport.org/api/1](https://services.worlddancesport.org/api/1)

The version 2 of the API root is (provisionally) here: [https://api.wdsf.org/api/2](https://api.wdsf.org/api/2)

There are 7 main entry points for the API

*   person data -> /api/1/person
*   couple data -> /api/1/couple
*   team data -> /api/1/team
*   competition data -> /api/1/competition
*   world ranking list -> /api/1/ranking
*   country list -> /api/1/country
*   age group list -> /api/1/age

### Testing

For testing purposes a sandbox API is available at [https://sandbox.worlddancesport.org/api/1](https://sandbox.worlddancesport.org/api/1). A copy of the live WDSF website with the data from the sandbox API is available at [https://staging.worlddancesport.org/](http://staging.worlddancesport.org/).

The sandbox and staging environment can be activated for a 16 hour period by going to the [developer console](https://my.wdsf.org/Developer/Staging). If you would like to use this feature please contact [webmaster@wdsf.org](mailto:webmaster@wdsf.org).

## Filtering

Each of the above entry point produce a list of entities.

To filter a list, query parameters can be appended to the requested URL. All filter parameters are described at the [API root](https://services.worlddancesport.org/api/1).

Example:

<table >

<tbody>

<tr>

<td>

<pre>GET /api/1/competition?from=2011-10-1&to-2011-10-31</pre>

</td>

</tr>

</tbody>

</table>

This request would reduce the list of competitions to the ones taking place in October 2011.

## Encoding and Format

All content being sent or received must be UTF-8 encoded.

All dates used are GMT and formatted as YYYY-MM-DDThh:mm:ss.

Decimal numbers use a dot (.) to separate the integer from the fraction part. 

# Request headers

## Content-Type

This header declares the type of content being sent to the service. This can be:

*   'application/worlddancesport.org.<span class="confluence-link">[media-type]</span>+xml'  
    for XML data
*   'application/worlddancesport.org.[<span class="confluence-link">media-type]</span>+json'  
    for JSON data

    <table>

    <tbody>

    <tr>

    <td>

    <pre>Content-Type: application/vnd.worlddancesport.competition+xml</pre>

    </td>

    </tr>

    </tbody>

    </table>

    See section [Media types](/wiki/spaces/PUB/pages/491735/Media+types) for all possible values of [media-type].

## Content-Encoding

Defines if the content being sent is compressed. It can be :

*   'gzip' for GZip compressed content
*   'deflate' for deflated content

<table>

<tbody>

<tr>

<td>

<pre>Content-Encoding: gzip</pre>

</td>

</tr>

</tbody>

</table>

If this header is missing the content is sent uncompressed.

## Accept

This defines in what form the requested content shall be delivered. Supported types are:

*   'application/xml' for XML content
*   'application/json' for JSON content

    <table>

    <tbody>

    <tr>

    <td>

    <pre>Accept: application/xml</pre>

    </td>

    </tr>

    </tbody>

    </table>

    This header is mandatory.

## Accept-Encoding

This defines in what form a requested content shall be encoded. Supported encodings are:

*   'gzip' for GZip compressed content
*   'deflate' for deflated content

    <table>

    <tbody>

    <tr>

    <td>

    <pre>Accept-Encoding: gzip</pre>

    </td>

    </tr>

    </tbody>

    </table>

    If this header is missing the content is sent uncompressed.

## Content-Length

The length of the content of a POST or PUT request (see [RFC2616](http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html))

<table>

<tbody>

<tr>

<td>

<pre>Content-Length: 13432</pre>

</td>

</tr>

</tbody>

</table>

## Authorization

Sends the authorization information to the API see [Authentication](https://github.com/jaykay-design/WDSF-API/wiki/Authentication).

<table>

<tbody>

<tr>

<td>

<pre>Authorization: Basic bm2ua45qgc6ba==</pre>

</td>

</tr>

</tbody>

</table>

# Response headers

## Content-Type

This header declares the type of content being sent from the service. This can be:

*   'application/worlddancesport.[<span class="confluence-link">media-type]</span>+xml'  
    for XML data
*   'application/worlddancesport.[m<span class="confluence-link">edia-type</span>]+json'  
    for JSON data

<table>

<tbody>

<tr>

<td>

<pre> Content-Type: application/vnd.worlddancesport.competition+xml</pre>

</td>

</tr>

</tbody>

</table>

See section [Media types](/wiki/spaces/PUB/pages/491735/Media+types) for all possible values of [media-type].

# Response codes

The service responds with standard HTTP status codes.  
The message content of the response contains further details.

If a service request was successful the service will respond with:

<table class="wrapped confluenceTable">

<tbody>

<tr>

<th>

Status code

</th>

<th>

Description

</th>

<th>

Response content

</th>

</tr>

<tr>

<td>

200 OK

</td>

<td>

The request was successful

</td>

<td>

The requested resource or a confirmation [message](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-applicationvndworlddancesportstatus)

</td>

</tr>

<tr>

<td>

201 Created

</td>

<td>

The resource was stored successfully

</td>

<td>

[message](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-applicationvndworlddancesportstatus) about the added resource

</td>

</tr>

<tr>

<td>

202 Accepted

</td>

<td>

The resource was updated successfully

</td>

<td>

[message](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-applicationvndworlddancesportstatus) about the updated resource

</td>

</tr>

</tbody>

</table>

Should a request have failed one of the following HTTP status codes will be returned.

<table class="wrapped confluenceTable">

<tbody>

<tr>

<th>

Status code

</th>

<th>

Description

</th>

<th>

Response content

</th>

</tr>

<tr>

<td>

401 Unauthorized

</td>

<td>

The authorization failed or is missing

</td>

<td>

none

</td>

</tr>

<tr>

<td>

403 Forbidden

</td>

<td>

Access to this resource is forbidden.

</td>

<td>

Error [message](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-applicationvndworlddancesportstatus)

</td>

</tr>

<tr>

<td>

404 Not Found

</td>

<td>

The requested resource does not exist.

</td>

<td>

Error [message](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-applicationvndworlddancesportstatus)

</td>

</tr>

<tr>

<td>

409 Conflict

</td>

<td>

The resource could not be added/updated because of a conflict.

</td>

<td>

Error [message](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-applicationvndworlddancesportstatus)

</td>

</tr>

<tr>

<td>

415 Unsupported Media Type

</td>

<td>

The 'Content-Type' or 'Accept' header is missing or not supported.

</td>

<td>

Error [message](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-applicationvndworlddancesportstatus)

</td>

</tr>

</tbody>

</table>
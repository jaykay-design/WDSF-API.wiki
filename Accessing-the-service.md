# General

## Uri

The service uses [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer) ([more](http://www.infoq.com/articles/subbu-allamaraju-rest)) as architecture. It can be accesses with a web browser (read only, maximum of 100 list items) or by an API consumer (read/write).

The current version of the API is 1 thus the root API uri is [https://services.worlddancesport.org/api/1](https://services.worlddancesport.org/api/1)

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

The sandbox and staging environment can be activated for a 4 hour period by going to the [developer console](https://www.worlddancesport.org/Developer). If you would like to use this feature please contact [webmaster@wdsf.org](mailto:webmaster@wdsf.org).

## Filtering

Each of the above entry point produce a list of entities.

To filter a list, query parameters can be appended to the requested URL. All filter parameters are described at the [API root](https://services.worlddancesport.org/api/1).

Example:

<table class="wysiwyg-macro" data-macro-name="code" data-macro-id="24b7fc31-de0e-4215-80a1-2a991c897038" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

<pre>GET /api/1/competition?from=2011-10-1&to-2011-10-31</pre>

</td>

</tr>

</tbody>

</table>

This request would reduce the list of competitions to the ones taking place in October 2011.

## Encoding and Format

All content being sent or received must be UTF-8 encoded.

All dates used are GMT and formatted as YYYY-MM-DDThh:mm:ss.

# Request headers

## Content-Type

This header declares the type of content being sent to the service. This can be:

*   'application/worlddancesport.org.<span class="confluence-link">[media-type]</span>+xml'  
    for XML data
*   'application/worlddancesport.org.[<span class="confluence-link">media-type]</span>+json'  
    for JSON data

    <table class="wysiwyg-macro" data-macro-name="noformat" data-macro-id="094f485d-b029-4900-b261-20ec7fbfae51" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e25vZm9ybWF0fQ&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

    <tbody>

    <tr>

    <td class="wysiwyg-macro-body">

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

<table class="wysiwyg-macro" data-macro-name="noformat" data-macro-id="ecd5b358-4cec-4c8d-ae48-751aaeba9703" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e25vZm9ybWF0fQ&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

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

    <table class="wysiwyg-macro" data-macro-name="noformat" data-macro-id="ae563011-f113-46ce-81a1-47e6c9b86fab" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e25vZm9ybWF0fQ&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

    <tbody>

    <tr>

    <td class="wysiwyg-macro-body">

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

    <table class="wysiwyg-macro" data-macro-name="noformat" data-macro-id="5aa66dc3-e108-4583-a1ed-9b0922b82837" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e25vZm9ybWF0fQ&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

    <tbody>

    <tr>

    <td class="wysiwyg-macro-body">

    <pre>Accept-Encoding: gzip</pre>

    </td>

    </tr>

    </tbody>

    </table>

    If this header is missing the content is sent uncompressed.

## Content-Length

The length of the content of a POST or PUT request (see [RFC2616](http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html))

<table class="wysiwyg-macro" data-macro-name="noformat" data-macro-id="08981f96-3e30-4140-aac1-24068c3dc221" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e25vZm9ybWF0fQ&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

<pre>Content-Length: 13432</pre>

</td>

</tr>

</tbody>

</table>

## Authorization

Sends the authorization information to the API see [Authentication](/wiki/spaces/PUB/pages/491733/Authentication).

<table class="wysiwyg-macro" data-macro-name="noformat" data-macro-id="032c60a1-675f-4e5f-9fc7-614b827b7541" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e25vZm9ybWF0fQ&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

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

<table class="wysiwyg-macro" data-macro-name="noformat" data-macro-id="75ce1753-3c76-44aa-a357-35b39d1e72a3" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e25vZm9ybWF0fQ&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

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

<th class="confluenceTh">

Status code

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Response content

</th>

</tr>

<tr>

<td class="confluenceTd">

200 OK

</td>

<td class="confluenceTd">

The request was successful

</td>

<td class="confluenceTd">

The requested resource or a confirmation [/wiki/spaces/itwg/pages/491692](/wiki/spaces/itwg/pages/491692)

</td>

</tr>

<tr>

<td class="confluenceTd">

201 Created

</td>

<td class="confluenceTd">

The resource was stored successfully

</td>

<td class="confluenceTd">

[/wiki/spaces/itwg/pages/491692](/wiki/spaces/itwg/pages/491692) about the added resource

</td>

</tr>

<tr>

<td class="confluenceTd">

202 Accepted

</td>

<td class="confluenceTd">

The resource was updated successfully

</td>

<td class="confluenceTd">

[/wiki/spaces/itwg/pages/491692](/wiki/spaces/itwg/pages/491692) about the updated resource

</td>

</tr>

</tbody>

</table>

Should a request have failed one of the following HTTP status codes will be returned.

<table class="wrapped confluenceTable">

<tbody>

<tr>

<th class="confluenceTh">

Status code

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Response content

</th>

</tr>

<tr>

<td class="confluenceTd">

401 Unauthorized

</td>

<td class="confluenceTd">

The authorization failed or is missing

</td>

<td class="confluenceTd">

none

</td>

</tr>

<tr>

<td class="confluenceTd">

403 Forbidden

</td>

<td class="confluenceTd">

Access to this resource is forbidden.

</td>

<td class="confluenceTd">

Error [/wiki/spaces/itwg/pages/491692](/wiki/spaces/itwg/pages/491692)

</td>

</tr>

<tr>

<td class="confluenceTd">

404 Not Found

</td>

<td class="confluenceTd">

The requested resource does not exist.

</td>

<td class="confluenceTd">

Error [/wiki/spaces/itwg/pages/491692](/wiki/spaces/itwg/pages/491692)

</td>

</tr>

<tr>

<td class="confluenceTd">

409 Conflict

</td>

<td class="confluenceTd">

The resource could not be added/updated because of a conflict.

</td>

<td class="confluenceTd">

Error [message](#)

</td>

</tr>

<tr>

<td class="confluenceTd">

415 Unsupported Media Type

</td>

<td class="confluenceTd">

The 'Content-Type' or 'Accept' header is missing or not supported.

</td>

<td class="confluenceTd">

Error [message](#)

</td>

</tr>

</tbody>

</table>
---
title: Resumable Uploads for HTTP
abbrev: Resumable Uploads
docname: draft-ietf-httpbis-resumable-upload-latest
category: std

ipr: trust200902
area: Web and Internet Transport
workgroup: HTTP
keyword: HTTP, upload, resumable
submissionType: IETF

stand_alone: yes
smart_quotes: no
pi: [toc, sortrefs, symrefs]

venue:
  group: HTTP
  type: Working Group
  home: https://httpwg.org/
  mail: ietf-http-wg@w3.org
  arch: https://lists.w3.org/Archives/Public/ietf-http-wg/
  repo: https://github.com/httpwg/http-extensions/labels/resumable-upload
github-issue-label: resumable-upload

author:
  -
    ins: M. Kleidl
    name: Marius Kleidl
    role: editor
    organization: Transloadit
    email: ietf@mariuskleidl.net
  -
    ins: G. Zhang
    name: Guoye Zhang
    role: editor
    organization: Apple Inc.
    email: guoye_zhang@apple.com
  -
    ins: L. Pardue
    name: Lucas Pardue
    role: editor
    organization: Apple
    email: lucas@lucaspardue.com


normative:
  HTTP: RFC9110
  HTTP-CACHING: RFC9111
  RFC9112:
    display: HTTP/1.1
  RFC9113:
    display: HTTP/2
  RFC9114:
    display: HTTP/3
  STRUCTURED-FIELDS: RFC9651
  PATCH: RFC5789
  PROBLEM: RFC9457
  URI: RFC3986

informative:
  SLOWLORIS:
    title: "Welcome to Slowloris - the low bandwidth, yet greedy and poisonous HTTP client!"
    author:
      -
        initials: R.
        surname: "\"RSnake\" Hansen"
    date: 2009-06
    target:
     "https://web.archive.org/web/20150315054838/http://ha.ckers.org/slowloris/"
  RFC8792:
  INCREMENTAL: RFC10036
  ORIGIN: RFC6454
  LINK: RFC8288

entity:
  SELF: "RFC nnnn"

--- abstract

HTTP data transfers can encounter interruption due to reasons such as canceled requests or dropped connections. If the intended recipient can indicate how much of the data was processed prior to interruption, a sender can resume data transfer at that point instead of attempting to transfer all of the data again. HTTP range requests support this concept of resumable downloads from server to client. This document describes a mechanism that supports resumable uploads from client to server using HTTP.

--- middle

# Introduction {#introduction}

HTTP data transfers can encounter interruption due to reasons such as canceled requests or dropped connections. If the intended recipient can indicate how much of the data was processed prior to interruption, a sender can resume data transfer at that point instead of attempting to transfer all of the data again. HTTP range requests (see {{Section 14 of HTTP}}) support this concept of resumable data transfers for downloads from server to client. While partial PUT is one method for uploading a partial representation (via the `Content-Range` header field in the request), there are caveats that affect its deployability; see {{Section 14.5 of HTTP}}.

Upload requests can be canceled for various reasons, including but not limited to:

explicit client cancellation:
: e.g., terminating a user-agent process

implicit client cancellation:
: e.g., terminating a tab, garbage collecting a process, or an internal error

explicit server cancellation:
: e.g., scheduled maintenance

implicit server cancellation:
: e.g., denial-of-service mitigation or an internal error

Connections can be dropped due to a variety of network or transport layer reasons triggered by endpoints or on-path elements.

This specification defines a new mechanism for resumable uploads from client to server that can seamlessly fall back to conventional uploads. When an upload is interrupted, clients can send subsequent requests to query the server state and use this information to send the remaining representation data. Alternatively, they can cancel the upload entirely. Unlike ranged downloads, this protocol does not support transferring an upload as multiple requests in parallel.

With resumable uploads, applications can recover from unintended interruptions. They can also interrupt an upload on purpose and resume it later, for example, when a user wants to pause the upload, the device's network connectivity changes, or bandwidth is needed for higher-priority tasks.

This document introduces the concept of an upload resource to facilitate resumable uploads ({{upload-resource}}). It defines new header fields to communicate the state of the upload ({{upload-offset-hdr}}, {{upload-complete-hdr}}, {{upload-length-hdr}}, and {{upload-limit-hdr}}) and the `104 (Upload Resumption Supported)` status code to indicate the resource's support for resumable uploads ({{status-code-104}}). It also defines the `application/partial-upload` media type to label partial representation data when resuming an upload ({{media-type-partial-upload}}).

# Conventions and Definitions

{::boilerplate bcp14-tagged}

Some examples in this document contain long lines that are folded, as described in {{RFC8792}}.

This document uses the following terminology from {{Section 3 of STRUCTURED-FIELDS}} to specify syntax and parsing: Item, Dictionary, Integer, and Boolean.

This document uses the following terms from {{Section 3 of HTTP}}: "representation", "representation data", "representation metadata", "content", "client", and "server".

This document uses the term "URI" as defined in {{URI}}.

This document uses the term "patch document" from {{PATCH}}.

An _upload resource_ is a temporary resource on the server that facilitates the resumable upload of one representation ({{upload-resource}}).

A _104 interim response_ is an interim response with the `104 (Upload Resumption Supported)` status code ({{status-code-104}}).

# Overview

Resumable uploads are supported in HTTP by a temporary resource, an _upload resource_ ({{upload-resource}}), that is separate from the resource being uploaded to and specific to that upload. By interacting with the upload resource, a client can retrieve the current offset of the upload ({{offset-retrieving}}), append to the upload ({{upload-appending}}), and cancel the upload ({{upload-cancellation}}).

The remainder of this section uses examples to illustrate different interactions with the upload resource. HTTP message exchanges, and thereby resumable uploads, use representation data (see {{Section 8.1 of HTTP}}). This means that resumable uploads can be used with many forms of content, such as static files, in-memory buffers, data from streaming sources, or on-demand generated data. Examples are purely illustrative and non-normative. Implementations follow the normative requirements in the other sections and the security considerations in {{security-considerations}}.

## Example 1: Complete Upload of Representation Data with Known Size {#example-1}

In this example, the client first attempts to upload representation data with a known size in a single HTTP request to the resource at `/project/123/files`. An interruption occurs and the client then attempts to resume the upload using subsequent HTTP requests to the upload resource at `/uploads/abc`.

1) The client notifies the server that it wants to begin an upload ({{upload-creation}}). The server reserves the required resources to accept the upload from the client and then sends an interim response to the client, signaling support for resumable uploads and the upload resource's URI via the `Location` header field ({{Section 10.2.2 of HTTP}}). The client can start sending the representation data in the request content immediately after the request header section. Alternatively, it can wait for the interim response first.

~~~ aasvg
Client                                  Server
|                                            |
| POST /project/123/files                    |
| Upload-Complete: ?1                        |
|                                            |
| [representation]                           |
|------------------------------------------->|
|                                            |
|                                            | Reserve resources
|                                            | for upload
|                                            |-----------------.
|                                            |                 |
|                                            |<----------------'
|                                            |
|            104 Upload Resumption Supported |
|            Location: /uploads/abc          |
|<-------------------------------------------|
|                                            |
X--------------Flow Interrupted--------------X
~~~
{: #fig-upload-creation title="Upload Creation"}

2) If the connection to the server is interrupted, the client might want to resume the upload. However, before this is possible, the client needs to know the amount of representation data that the server processed before the interruption. It does so by retrieving the offset ({{offset-retrieving}}) from the upload resource.

~~~ aasvg
Client                                       Server
|                                                 |
| HEAD /uploads/abc                               |
|------------------------------------------------>|
|                                                 |
|                                204 No Content   |
|                                Upload-Offset: X |
|<------------------------------------------------|
|                                                 |
~~~
{: #fig-offset-retrieving title="Offset Retrieval"}

3) The client can resume the upload by sending the remaining representation data to the upload resource ({{upload-appending}}), appending to the already stored representation data in the upload using the `application/partial-upload` media type. The `Upload-Offset` header field is included to ensure that the client and server agree on the offset that the upload resumes from. Once the remaining representation data is transferred, the server processes the entire representation and responds with whatever the initial request to `/project/123/files` would have produced if it had not been interrupted, e.g., a `201 (Created)` response.

~~~ aasvg
Client                                       Server
|                                                 |
| PATCH /uploads/abc                              |
| Upload-Complete: ?1                             |
| Upload-Offset: X                                |
| Content-Type: application/partial-upload        |
|                                                 |
| [representation from offset X]                  |
|------------------------------------------------>|
|                                                 |
|                                     201 Created |
|                             Upload-Complete: ?1 |
|<------------------------------------------------|
|                                                 |
~~~
{: #fig-upload-appending title="Upload Append"}

4) If the client is not interested in completing the upload, it can cancel the upload ({{upload-cancellation}}). The server can then release the upload resource and any associated representation data.

~~~ aasvg
Client                                       Server
|                                                 |
| DELETE /uploads/abc                             |
|------------------------------------------------>|
|                                                 |
|                                  204 No Content |
|<------------------------------------------------|
|                                                 |
~~~
{: #fig-upload-cancellation title="Upload Cancellation"}

## Example 2: Upload as a Series of Parts {#example-2}

In some cases, clients might prefer to upload a representation as a series of parts sent serially across multiple HTTP messages. One use case is to overcome server limits on HTTP message content size. Another use case is where the client does not know the final size of the representation data, such as when the data originates from a streaming source.

This example shows how the client, communicating with a resource known to support resumable uploads, can upload parts of a representation incrementally.

1) The client is aware that the target resource supports resumable uploads and therefore starts the upload with the `Upload-Complete` header field set to false and the first part of the representation.

~~~ aasvg
Client                                       Server
|                                                 |
| POST /project/123/files                         |
| Upload-Complete: ?0                             |
|                                                 |
| [partial representation]                        |
|------------------------------------------------>|
|                                                 |
|                                     201 Created |
|                          Location: /uploads/abc |
|<------------------------------------------------|
|                                                 |
~~~
{: #fig-upload-creation-incomplete title="Upload Creation with Partial Representation Data"}

2) Next, intermediate parts are appended ({{upload-appending}}) with the `Upload-Complete` header field set to false, indicating that they are not the last part of the representation data.

~~~ aasvg
Client                                       Server
|                                                 |
| PATCH /uploads/abc                              |
| Upload-Complete: ?0                             |
| Upload-Offset: X                                |
| Content-Type: application/partial-upload        |
|                                                 |
| [partial representation from offset X]          |
|------------------------------------------------>|
|                                                 |
|                                  204 No Content |
|<------------------------------------------------|
|                                                 |
~~~
{: #fig-upload-appending-incomplete title="Appending Partial Representation Data to Upload"}

3) If the connection was interrupted, the client might want to resume the upload, similar to the previous example ({{example-1}}). The client retrieves the offset ({{offset-retrieving}}) to learn the amount of representation data processed by the server and then continues appending the remaining parts to the upload as in the previous step.

~~~ aasvg
Client                                       Server
|                                                 |
| HEAD /uploads/abc                               |
|------------------------------------------------>|
|                                                 |
|                                  204 No Content |
|                                Upload-Offset: Y |
|<------------------------------------------------|
|                                                 |
| PATCH /uploads/abc                              |
| Upload-Complete: ?0                             |
| Upload-Offset: Y                                |
| Content-Type: application/partial-upload        |
|                                                 |
| [partial representation from offset Y]          |
|------------------------------------------------>|
|                                                 |
|                                  204 No Content |
|<------------------------------------------------|
|                                                 |
~~~
{: #fig-upload-resume-incomplete title="Resuming an Interrupted Upload"}

4) The request to append the last part of the representation data has the `Upload-Complete` header field set to true to indicate the complete transfer. Once the remaining representation data is transferred, the server processes the entire representation and responds with whatever the initial request to `/project/123/files` would have produced if its representation had been fully transferred and processed, e.g., a `201 (Created)` response.


~~~ aasvg
Client                                       Server
|                                                 |
| PATCH /uploads/abc                              |
| Upload-Complete: ?1                             |
| Upload-Offset: Z                                |
| Content-Type: application/partial-upload        |
|                                                 |
| [remaining representation from offset Z]        |
|------------------------------------------------>|
|                                                 |
|                                     201 Created |
|                             Upload-Complete: ?1 |
|<------------------------------------------------|
|                                                 |
~~~
{: #fig-upload-appending-last-chunk title="Appending Remaining Representation Data"}

# Upload Resource {#upload-resource}

A resumable upload is enabled through interaction with an upload resource. When a resumable upload begins, the server is asked to create an upload resource through a request to another resource ({{upload-creation}}). Using this upload resource, the client can query the upload progress ({{offset-retrieving}}), append representation data ({{upload-appending}}), or cancel the upload ({{upload-cancellation}}). The server is responsible for persisting the state of the upload resource (see below) and updating it as the upload progresses. Limits ({{upload-limits}}) can also apply to the upload resource.

An upload resource is specific to the upload of one representation. For uploading multiple representations, multiple upload resources have to be used.

Server implementations need to decide how long to retain an upload resource after the upload is complete. The server can clean up the upload resource and make it inaccessible immediately. Keeping it longer lets a client that missed the final response verify the upload's state, at a cost to the server.

An upload resource SHOULD be unique. Reuse of a URI for a different upload resource SHOULD be avoided in order to reduce the chance of misdirected or corrupted upload resources, as well as the potential security issues described in {{security-uri}}.

If the client receives a `3xx (Redirection)` response to a request to the upload resource, and the response does not complete the upload ({{origin}}), the client is not expected to follow the redirect, because this protocol does not define how an upload continues at a different URI.

The state of an upload includes the following properties that are tracked by the server.

## Offset {#upload-offset}

The offset is the number of bytes from the representation data that have been processed, either during the creation of the upload resource ({{upload-creation}}) or by appending to it ({{upload-appending}}). The offset is required when appending representation data to synchronize the client and resource regarding the amount of transferred representation data.

The offset reflects application-level processing for the upload. Data might have been delivered and acknowledged at the transport layer without yet being reflected in the offset.

Representation data processed by the upload resource cannot be removed again and, therefore, the offset as seen by the client MUST NOT decrease. Clients can use this guarantee to free resources associated with transferred representation data, as no retransmission of it will be necessary. If the server loses any part of the state, it MUST deactivate the upload resource and reject further interaction with it.

### Upload-Offset {#upload-offset-hdr}

The `Upload-Offset` request and response header field is an Item Structured Header Field of type Integer ({{Section 3.3.1 of STRUCTURED-FIELDS}}). Its value is a non-negative Integer and indicates the current offset, as viewed by the message sender. Other values MUST cause the entire header field to be ignored. This document does not define parameters for `Upload-Offset`; unknown parameters MUST be ignored.

The client can learn the current offset in three ways:

- The offset can be explicitly retrieved from the upload resource ({{offset-retrieving}}).
- Interim responses for creating the upload ({{upload-creation}}) or appending ({{upload-appending}}), and their final responses with a non-`2xx` status code and the `Upload-Complete: ?0` header field, can include the `Upload-Offset` header field.
- Final responses for appending representation data ({{upload-appending}}) with a `2xx (Successful)` status code and the `Upload-Complete: ?0` header field acknowledge that the entire request content was received and the offset increased by the length of the appended representation data. If present, the `Upload-Offset` header field value MUST match this inferred offset.

## Completeness {#upload-complete}

An upload is incomplete until it is explicitly marked as complete by the client or the server. After this point, no more representation data can be appended.

### Upload-Complete {#upload-complete-hdr}

The `Upload-Complete` request and response header field is an Item Structured Header Field of type Boolean ({{Section 3.3.6 of STRUCTURED-FIELDS}}). Other values MUST cause the entire header field to be ignored. This document does not define parameters for `Upload-Complete`; unknown parameters MUST be ignored.

An upload is marked as complete either when a request for creating the upload resource ({{upload-creation}}) or appending to it ({{upload-appending}}) includes the `Upload-Complete` header field set to true and the request content was fully processed, or when a response includes the field set to true.

In an upload creation response ({{upload-creation}}) or an upload append response ({{upload-appending}}), the `Upload-Complete` header field indicates where the response comes from: true means the target resource of the initial request, and false means the resumable upload protocol. After a response with the `Upload-Complete` header field set to true, the client SHOULD NOT resume the upload.

Note that the `Upload-Complete` header field can be true even when the full representation data was not transmitted, because the target resource can generate an early response. Also note that it can be false in response to an invalid request to a completed upload.

## Length {#upload-length}

The length is the number of bytes of the representation data. It might not be known when starting the transfer, for example, because the representation is taken from a streaming source. The length will, however, be known at the latest when the client completes the upload ({{upload-complete}}).

A client SHOULD communicate the representation's length to the server as soon as it becomes known, without waiting for the upload to complete. This aids resource management and allows early validation. A request that creates the upload resource ({{upload-creation}}) or appends to it ({{upload-appending}}) has two possible indicators of the length:

1. If the request includes the `Upload-Complete` header field set to true, the request content is the remaining representation data. The representation's length is then the sum of the current offset ({{upload-offset}}) and the request content's length, which might be announced in the `Content-Length` header field.
2. The request can include the `Upload-Length` header field defined below.

If indicators (1) and (2) are both present in the same request, their indicated lengths MUST match. The representation's length, if known, MUST stay consistent across subsequent requests. A server SHOULD respond to a request with inconsistent length indicators with a `400 (Bad Request)` status code and the `Upload-Complete` header field set to false, and can use the problem type {{PROBLEM}} of "https://iana.org/assignments/http-problem-types#inconsistent-upload-length" ({{inconsistent-length}}) to indicate why.

Note that the length and offset values do not determine whether an upload is complete. Instead, the client uses the `Upload-Complete` header field ({{upload-complete-hdr}}) to indicate that a request completes the upload. The offset could match the length, but the upload can still be incomplete.

### Upload-Length {#upload-length-hdr}

The `Upload-Length` request and response header field is an Item Structured Header Field of type Integer ({{Section 3.3.1 of STRUCTURED-FIELDS}}). Its value is a non-negative Integer and indicates the representation's length. Other values MUST cause the entire header field to be ignored. This document does not define parameters for `Upload-Length`; unknown parameters MUST be ignored.

The `Upload-Length` field can be used in response to an offset retrieval; see {{offset-retrieving-server}}.

# Upload Limits {#upload-limits}

A server can limit an upload, for example, in its total size, in the size of each request, or in how long the upload resource remains available. The server announces these limits to the client in the `Upload-Limit` header field ({{upload-limit-hdr}}), so the client can adhere to them.

A client usually learns the limits when the upload resource is created ({{upload-creation}}). It can learn them before that through an `OPTIONS` request ({{upload-limits-options}}).

## Upload-Limit {#upload-limit-hdr}

The `Upload-Limit` response header field is a Dictionary Structured Header Field ({{Section 3.2 of STRUCTURED-FIELDS}}). Other values MUST cause the entire header field to be ignored. Receivers of the `Upload-Limit` header field parse the Dictionary as described in {{Section 4.2 of STRUCTURED-FIELDS}}. Where the Dictionary is successfully parsed, this document places the following additional requirements on Dictionary members.

A member with an unknown key MUST be ignored. A member with a known key is only valid if it has the expected type and its value is within the permitted range. Some members are related and their values can specify a combined range, which has its own definition of validity.

Receiving an invalid member or members that specify an invalid combined range is an error. It MUST cause the entire `Upload-Limit` header field to be ignored, or alternatively the complete HTTP message MUST be treated as malformed.

This document does not define parameters for Dictionary member values; unknown parameters MUST be ignored.

The following key-value pairs are defined.

### max-size {#upload-limit-max-size}

The `max-size` limit specifies a maximum size, in bytes, for the representation data. The value is an Integer greater than zero; a value of zero would only permit empty uploads.

The server might not create an upload resource if the representation's length ({{upload-length}}) deduced from the upload creation request is larger than the maximum size. The server might also deactivate the upload resource if the offset ({{upload-offset}}) exceeds the maximum size.

### min-size {#upload-limit-min-size}

The `min-size` limit specifies a minimum size, in bytes, for the representation data. The value is a non-negative Integer. It MUST NOT be greater than the `max-size` value, if present.

The server might not create an upload resource if the representation's length ({{upload-length}}) deduced from the upload creation request is smaller than the minimum size or no length can be deduced at all. Resumable uploads impose additional overhead on the server, which might not be acceptable for small representations. Requests with representation data below this value might still be accepted by the server, although without the ability to resume them.

### max-append-size {#upload-limit-max-append-size}

The `max-append-size` limit specifies a maximum size, in bytes, for the request content in a single upload append ({{upload-appending}}) or upload creation ({{upload-creation}}) request. The value is an Integer greater than zero; a value of zero would only permit requests with no content.

The server might reject requests exceeding this limit. A client that is aware of this limit MUST NOT send larger upload append or upload creation requests.

### min-append-size {#upload-limit-min-append-size}

The `min-append-size` limit specifies a minimum size, in bytes, for the request content in a single upload append ({{upload-appending}}) or upload creation ({{upload-creation}}) request. The value is a non-negative Integer. It MUST NOT be greater than the `max-append-size` or `max-size` values, if present. This limit does not apply to upload creation requests with no content, or to requests completing the upload by including the `Upload-Complete: ?1` header field.

The server might reject requests below this limit. A client that is aware of this limit MUST NOT send smaller upload append or upload creation requests.

### max-age {#upload-limit-max-age}

The `max-age` limit specifies the remaining lifetime, in seconds, of the upload resource, counted from the generation of the response. The value is a non-negative Integer.

After the resource's lifetime is reached, the server might make the upload resource inaccessible.

## Use with OPTIONS {#upload-limits-options}

Before creating an upload resource, a client can send an `OPTIONS` request to discover whether the resource supports resumable uploads and to learn potential limits. The request does not include the `Upload-Complete` header field; otherwise, it would be a request to create an upload resource ({{upload-creation}}).

When responding to such a request, if the target resource supports the creation of a resumable upload resource ({{upload-creation}}), the server MUST include the `Upload-Limit` header field with the corresponding limits in the response. If a server is configured such that all of its resources support the creation of upload resources with identical limits, it SHOULD include the `Upload-Limit` header field in response to an `OPTIONS` request for the target `*` (if this target is supported).

In an `OPTIONS` response, the presence of the `Upload-Limit` header field signals support for resumable uploads, even when the server applies no limits. An empty Dictionary is equivalent to omitting the field ({{Section 3.2 of STRUCTURED-FIELDS}}), so it cannot carry this signal. If the server does not apply any limits, it MUST send `min-size=0`.

To reduce the likelihood of failing requests, the limits announced in an `OPTIONS` response SHOULD NOT be less restrictive than the limits applied to an upload once the upload resource has been created, unless the request to create an upload resource included additional information that warrants different limits. For example, a server might announce a general maximum size limit of 1 GB, but reduce it to 100 MB when the media type indicates an image.

## Limit Changes {#upload-limits-changes}

Throughout the lifetime of the upload resource, limits SHOULD NOT change in a way that causes failures for clients adhering to the initially discovered limits. If the client discovers that it cannot continue the upload while adhering to the limits, it SHOULD stop the current request immediately ({{request-cancellation}}) and cancel the upload ({{upload-cancellation}}).

The following recommendations for limit changes can minimize the risk of causing upload failures:

* `max-size` and `max-append-size` SHOULD NOT decrease.
* `min-size` and `min-append-size` SHOULD NOT increase.
* Between subsequent responses, the end of the upload resource's lifetime as implied by `max-age` SHOULD NOT decrease.

## Limit Violations {#upload-limits-violations}

When a request is rejected because limits were violated, the response SHOULD include the `Upload-Limit` header field carrying all limits of the corresponding upload if possible. This might not be possible if intermediaries enforce limits.

Servers, including intermediaries, can (and often do) apply restrictions on the size of individual request message content. There is no standard mechanism to communicate such existing size restriction. A server that implements one can respond with a `413 (Content Too Large)` status code; see {{Section 15.5.14 of HTTP}}. Appending to an upload resource, as a series of appends, can be used to upload data up to the `max-size` limit ({{upload-limit-max-size}}) without encountering per-message limits. Servers might apply restrictions that are smaller than the append limits, which would also result in a failed request.

When a client receives a response with a `413 (Content Too Large)` status code during upload creation ({{upload-creation}}) or append ({{upload-appending}}), it SHOULD retry the request with a smaller size residing between `min-append-size` ({{upload-limit-min-append-size}}) and `max-append-size` ({{upload-limit-max-append-size}}). If these limits are unknown at the time of receiving such a response, the client can attempt to discover them through an `OPTIONS` request ({{upload-limits-options}}). Retrying with the same request content size will likely yield the same error response. Cases where the request content size matches the `min-append-size` limit yet fails with a `413 (Content Too Large)` response might indicate a deployment mismatch that cannot be recovered from.

# Upload Creation {#upload-creation}

## Client Behavior

A client can start a resumable upload from any request that can carry content by including the `Upload-Complete` header field ({{upload-complete-hdr}}). Any method that allows content can be used, such as `POST`, `PUT`, and `PATCH`. The request can benefit from incremental delivery; see {{incremental}}.

The `Upload-Complete` header field is set to true if the request content includes the entire representation data that the client intends to upload. This is also a requirement for transparently upgrading to resumable uploads from conventional uploads ({{upgrading-uploads}}).

If the client knows the representation's length, it SHOULD indicate the length in the request to help the server allocate necessary resources for the upload and provide early feedback if the representation violates a limit ({{upload-limits}}), as described in {{upload-length}}.

Clients are not required to discover limits ({{upload-limits}}) before starting the upload and might therefore be initially unaware of limits enforced by the server. However, the client SHOULD respect any limits announced during the upload process in the `Upload-Limit` header field in interim or final responses. In particular, if the allowed maximum size is less than the amount of representation data the client intends to upload, the client SHOULD stop the current request immediately ({{request-cancellation}}) and cancel the upload ({{upload-cancellation}}). If the client knows that the representation data is smaller than `min-size` ({{upload-limit-min-size}}), it cannot expect resumability to be offered. The client might still attempt to transfer the representation in a single request, either in a request with the `Upload-Complete` header field set to true (see {{upgrading-uploads}}) or via a conventional upload.

The request content can be empty. If the `Upload-Complete` header field is then set to true, the client intends to upload an empty representation. An `Upload-Complete` header field set to false is also valid. This can be used to retrieve the upload resource's URI before transferring any representation data. Since interim responses are optional, this technique provides another mechanism to learn the URI, at the cost of an additional round trip before data upload can commence.

Representation metadata included in the initial request (see {{Section 8 of HTTP}}) can affect how servers act on the uploaded representation data. The `Content-Type` header field indicates the media type of the representation. The `Content-Encoding` header field names the content codings applied to the representation.

If the client receives a final response that marks the upload as complete, the response comes from the target resource of the initial request ({{upload-complete-hdr}}). Note that this does not necessarily indicate success. `4xx (Client Error)` or `5xx (Server Error)` status codes indicate in this case an error occurred while processing the representation, and therefore, resuming the upload would not resolve this error.

If the client sent the `Upload-Complete` header field set to true and receives a final response without the `Upload-Complete` header field, the upload is complete and the response comes from the target resource of the initial request when:

- the response has a `2xx (Successful)` status code, or
- the client did not receive the upload resource's URI in a `104 (Upload Resumption Supported)` interim response. The client then has no upload resource to resume, for example because the server does not support resumable uploads ({{upgrading-uploads}}).

Otherwise, if the client received the upload resource's URI in a `104 (Upload Resumption Supported)` interim response and the final response has a `5xx (Server Error)` status code, the client can resume the upload ({{retry}}).

If the client sent the `Upload-Complete` header field set to false and receives a `2xx (Successful)` final response with the `Upload-Complete` header field set to false, the `Location` header field points the client to the created upload resource. The client can continue appending representation data to it ({{upload-appending}}).

If the client receives a `4xx (Client Error)` or `5xx (Server Error)` final response that does not mark the upload as complete, or if it did not receive a final response, it can apply the heuristics described in {{retry}} to retry or resume the upload.

## Server Behavior

Upon receiving a request with the `Upload-Complete` header field, the server can choose to offer resumption support for this request by creating an upload resource. If so, the server SHOULD announce the upload resource by sending an interim response with the `104 (Upload Resumption Supported)` status code unless the server is not capable of sending interim responses. The interim response allows the client to resume the upload even if the message exchange gets later interrupted. When sent, it MUST include `Location` header field pointing to the upload resource and MUST include the `Upload-Limit` header field with the corresponding limits ({{upload-limits}}) if any.

The target resource of the initial request is responsible for processing the representation data transferred in the resumable upload according to the method and header fields in the initial request. The upload resource, on the other hand, enables resuming the transfer.

If the `Upload-Complete` request header field is set to true, the client intends to transfer the entire representation data in one request. If the request content was fully processed, no resumable upload is needed and the server proceeds to process the request and generate a response. Any `2xx (Successful)` response that the server generates for such a request MUST mark the upload as complete.

If the `Upload-Complete` request header field is set to false, the client intends to transfer the representation over multiple requests. If the request content was fully processed, the server acknowledges the upload by sending a `2xx (Successful)` response with the `Upload-Complete` header field set to false. The response MUST include the `Location` header field pointing to the upload resource and MUST include the `Upload-Limit` header field with the corresponding limits if any. Servers are RECOMMENDED to use the `201 (Created)` status code.

The server MUST record the representation's length according to {{upload-length}} if the `Upload-Length` or `Upload-Complete: ?1` header fields are included in the request. If the representation's length is known, the server MUST NOT let the offset exceed it: if processing a request's content would take the offset past the length, the server MUST reject the request, deactivate the upload resource, and reject any further interaction with it. It is not sufficient to rely on the `Content-Length` header field for enforcement because this header field might not be present.

While the request content is being processed, the server SHOULD send interim responses with a `104 (Upload Resumption Supported)` status code and the `Upload-Offset` header field set to the current offset to inform the client about the upload progress.

Every response to the same request that identifies the upload resource in the `Location` header field MUST use the same URI. A final response with `Upload-Complete: ?1` is the result of processing the representation, so its `Location` header field can identify a different resource. Clients SHOULD check that the upload resource URI does not change, and SHOULD stop the current request immediately ({{request-cancellation}}) and cancel the upload ({{upload-cancellation}}) if it does.

The server SHOULD NOT generate a response with a `3xx (Redirection)` status code and the `Upload-Complete: ?0` header field because the upload resource's URI is expected to remain the same for the lifetime of the upload. See {{origin}} for redirecting a response that completes the upload.

The server might not process the entire request content when the upload is interrupted, for example, because of a dropped connection or a canceled request. In this case, the server SHOULD append as much of the request content as possible to the upload resource, allowing the client to resume the upload from where it was interrupted. The upload resource MUST NOT be considered complete in this case.

## Examples {#upload-creation-example}

A) The following example shows an upload creation, where all 123456789 bytes are transferred in the initial request. The server sends multiple interim responses and one final response from processing the uploaded representation.

~~~ http-message
POST /project/123/files HTTP/1.1
Host: example.com
Content-Length: 123456789
Upload-Length: 123456789
Upload-Complete: ?1

[content (123456789 bytes)]
~~~

~~~ http-message
HTTP/1.1 104 Upload Resumption Supported
Location: https://example.com/upload/b530ce8ff
Upload-Limit: max-size=1234567890

HTTP/1.1 104 Upload Resumption Supported
Upload-Offset: 23456789

HTTP/1.1 201 Created
Upload-Complete: ?1
Location: https://example.com/project/123/files/b530ce8ff
Content-Type: application/json

{"attachmentId": "b530ce8ff"}
~~~

B) The following example shows an upload creation, where only the first 23456789 bytes of a 123456789-byte upload are transferred. The server acknowledges the processed representation data and that the upload is not complete yet. The client can continue appending data.

~~~ http-message
POST /upload HTTP/1.1
Host: example.com
Upload-Complete: ?0
Content-Length: 23456789
Upload-Length: 123456789

[partial content (23456789 bytes)]
~~~

~~~ http-message
HTTP/1.1 104 Upload Resumption Supported
Location: https://example.com/upload/3fd4994ad
Upload-Limit: max-size=1234567890

HTTP/1.1 201 Created
Location: https://example.com/upload/3fd4994ad
Upload-Complete: ?0
Upload-Limit: max-size=1234567890
~~~

C) The following example shows an upload creation, where the server responds with a `5xx (Server Error)` status code. Thanks to the interim response containing the upload resource URI, the client can resume the upload.

~~~ http-message
POST /upload HTTP/1.1
Host: example.com
Upload-Complete: ?1
Content-Length: 123456789
Upload-Length: 123456789

[content (123456789 bytes)]
~~~

~~~ http-message
HTTP/1.1 104 Upload Resumption Supported
Location: https://example.com/upload/0587fa44b

HTTP/1.1 500 Internal Server Error
~~~

D) The following example shows an upload creation being rejected by the server because the request content cannot be decoded. The `Upload-Complete` header field in the response is set to true because, after the decoding failure, the server does not want the rest of the representation and considers the upload complete. The client cannot continue the upload.

~~~ http-message
POST /upload-gzip HTTP/1.1
Host: example.com
Upload-Complete: ?0
Content-Length: 23456789
Upload-Length: 123456789
Content-Encoding: gzip

[corrupted gzip content]
~~~

~~~ http-message
HTTP/1.1 104 Upload Resumption Supported
Location: https://example.com/upload/6723cdf37

HTTP/1.1 400 Bad Request
Upload-Complete: ?1
~~~

# Offset Retrieval {#offset-retrieving}

## Client Behavior

If the client wants to resume the upload after an interruption, it has to know the amount of representation data processed by the upload resource so far. It can fetch the offset by sending a `HEAD` or `GET` request to the upload resource. Using `HEAD` is RECOMMENDED, since response content is not required for resumption. In a successful response, the `Upload-Offset` header field indicates the offset from which the client can continue the upload by appending representation data ({{upload-appending}}).

The offset can be less than or equal to the number of bytes of representation data that the client has already sent. The client is expected to handle backtracking of a reasonable length. On the other hand, the offset can be greater than the amount of sent representation data, for example, if the server already has data from an earlier attempt to upload the same representation. If the client is not able to provide the representation data at the given offset, the upload MUST be considered a failure. The client then MUST NOT continue the upload and SHOULD cancel the upload ({{upload-cancellation}}).

The client MUST NOT retrieve the offset while it is still creating ({{upload-creation}}) or appending to ({{upload-appending}}) the same upload resource, because the server might terminate the in-progress request ({{concurrency}}).

If the client receives a `2xx (Successful)` response with a valid `Upload-Offset` header field, the client can continue appending representation data to it ({{upload-appending}}).

If the client receives a `2xx (Successful)` response without a valid `Upload-Offset` header field, a `4xx (Client Error)` or `5xx (Server Error)` response, or if it did not receive a response, the client MAY retry retrieving the offset. Otherwise, the upload is considered a failure.

## Server Behavior {#offset-retrieving-server}

A successful response to a `HEAD` or `GET` request to an upload resource

- MUST include the offset in the `Upload-Offset` header field ({{upload-offset-hdr}}),
- MUST indicate the limits in the `Upload-Limit` header field ({{upload-limits}}) if any, and
- SHOULD include the `Cache-Control` header field with the value `no-store` to prevent HTTP caching ({{HTTP-CACHING}}).

The server SHOULD NOT generate a response with a `3xx (Redirection)` status code because the upload resource's URI is expected to remain the same for the lifetime of the upload.

A client does not require response content for an offset retrieval request in order to successfully resume an upload. Therefore, serving response content for a `GET` request is unexpected. Its meaning is not defined by this protocol.

## Examples {#offset-retrieving-example}

The following example shows an offset retrieval request. The server indicates the current offset and that the upload is not complete yet. The client can continue to append representation data.

~~~ http-message
HEAD /upload/c35e2cd29 HTTP/1.1
Host: example.com
~~~

~~~ http-message
HTTP/1.1 204 No Content
Upload-Complete: ?0
Upload-Offset: 25000000
Upload-Length: 100000000
Upload-Limit: max-age=3600
Cache-Control: no-store
~~~

# Upload Append {#upload-appending}

## Client Behavior

A client can continue the upload and append representation data by sending a `PATCH` request with the `application/partial-upload` media type ({{media-type-partial-upload}}) to the upload resource. The request content is the representation data to append. The request can benefit from incremental delivery; see {{incremental}}.

The client MUST indicate the offset of the request content inside the representation data by including the `Upload-Offset` header field. To ensure that the upload resource accepts the request, the client SHOULD take the offset from the most recent offset retrieval ({{offset-retrieving}}), upload creation ({{upload-creation}}), or upload append response.

The request content is the representation data to append, so the patch document has no content coding of its own. A content coding would make the request content differ from the representation data that the offset ({{upload-offset}}) and length ({{upload-length}}) count. Therefore, the request MUST NOT include a `Content-Encoding` header field (see {{Section 8.4 of HTTP}}). Content codings of the representation, if any, are announced only in the upload creation request ({{upload-creation}}).

The request MUST include the `Upload-Complete` header field. Its value is true in two cases:

- the request has content that is the end of the representation data. Once the content is fully processed by the server, the upload is complete.
- the request has no content. Once the request is processed by the server, the upload is complete. This usage requires the full representation data to have been processed during prior requests.

If the client receives a final response that marks the upload as complete, the response comes from the target resource of the initial request ({{upload-complete-hdr}}). Note that this does not necessarily indicate success. `4xx (Client Error)` or `5xx (Server Error)` status codes indicate in this case an error occurred while processing the representation, and therefore, resuming the upload would not resolve this error.

If the client sent the `Upload-Complete` header field set to false and receives a `2xx (Successful)` final response with the `Upload-Complete` header field set to false, the entire request content was appended to the upload resource ({{upload-offset-hdr}}). The client can continue appending representation data to it.

If the client receives a `4xx (Client Error)` or `5xx (Server Error)` final response that does not mark the upload as complete, or if it did not receive a final response, it can apply the heuristics described in {{retry}} to retry or resume the upload. Otherwise, the upload is considered a failure.

## Server Behavior

A server applies a `PATCH` request with the `application/partial-upload` media type ({{media-type-partial-upload}}) to an upload resource by appending the patch document in the request content.

The server might not process the entire patch document when the upload is interrupted, for example, because of a dropped connection or a canceled request. In this case, the server SHOULD append as much of the patch document as possible to the upload resource, starting at its beginning and without discontinuities. Appending a continuous section starting at the patch document's beginning constitutes a successful PATCH as defined in {{Section 2 of PATCH}}. Saving the processed data allows the client to resume the upload from where it was interrupted. The upload resource MUST NOT be considered complete in this case.

If the `Upload-Offset` request header field value does not match the current offset ({{upload-offset}}), the server MUST reject the request with a `409 (Conflict)` status code and the `Upload-Complete` header field set to false. The response MUST include the correct offset in the `Upload-Offset` header field. The response can use the problem type {{PROBLEM}} of "https://iana.org/assignments/http-problem-types#mismatching-upload-offset" ({{mismatching-offset}}).

If an upload append request is missing a valid `Upload-Offset` header field, a valid `Upload-Complete` header field, or both, the server SHOULD respond with a `400 (Bad Request)` status code and the `Upload-Complete` header field set to false.

The patch document cannot have a content coding of its own. A content coding would make the request content differ from the representation data that the offset ({{upload-offset}}) and length ({{upload-length}}) count. Therefore, if the request includes a `Content-Encoding` header field, the server SHOULD respond with a `415 (Unsupported Media Type)` status code and the `Upload-Complete` header field set to false.

If the `Upload-Complete` request header field is set to true, the client intends to transfer the remaining representation data in one request. If the request content was fully processed, the upload is marked as complete and the server SHOULD generate the response that matches what the target resource of the initial upload creation request ({{upload-creation}}) would have generated if it had processed the entire representation in the initial request. However, the response MUST include the `Upload-Complete` header field set to true, allowing clients to identify whether a response, in particular error responses, is related to the resumable upload itself or the processing of the uploaded representation. Any `2xx (Successful)` response that the server generates for such a request MUST mark the upload as complete.

The upload resource's URI is commonly different from the URI of the target resource of the initial request and might even be on a different origin ({{origin}}). Relative references in header fields of the response that completes the upload are therefore resolved against the upload resource URI rather than the URI of the target resource of the initial request, so they might identify a different resource than intended. This applies in particular to the Location ({{Section 10.2.2 of HTTP}}), Content-Location ({{Section 8.7 of HTTP}}), and Link ({{Section 3 of LINK}}) header fields. When generating or forwarding such a response, the server SHOULD NOT include a relative reference unless it resolves to the same URI against the upload resource URI and the target URI of the initial request. The server MAY convert relative references to absolute URIs resolved against the target URI of the initial request.

If the `Upload-Complete` request header field is set to false, the client intends to transfer the remaining representation data over multiple requests. If the request content was fully processed, the server acknowledges the appended data by sending a `2xx (Successful)` response with the `Upload-Complete` header field set to false.

Even if the upload is complete ({{upload-complete}}) from the server's perspective and the final response from the target resource of the initial request has already been sent, the client might still perform an upload append after an offset retrieval ({{offset-retrieving}}) due to the response being lost during transmission. The server can choose to replay the final response to the client if the request to append to the completed upload is valid.

The server MUST record the representation's length according to {{upload-length}} if the `Upload-Length` or `Upload-Complete: ?1` header fields are included in the request. If the representation's length is known, the server MUST NOT let the offset exceed it: if appending a request's content would take the offset past the length, the server MUST reject the request, deactivate the upload resource, and reject any further interaction with it. It is not sufficient to rely on the `Content-Length` header field for enforcement because this header field might not be present.

While the request content is being processed, the server SHOULD send interim responses with a `104 (Upload Resumption Supported)` status code and the `Upload-Offset` header field set to the current offset to inform the client about the upload progress. These interim responses MUST NOT include the `Location` header field.

The server SHOULD NOT generate a response with a `3xx (Redirection)` status code and the `Upload-Complete: ?0` header field because the upload resource's URI is expected to remain the same for the lifetime of the upload. See {{origin}} for redirecting a response that completes the upload.

## Examples {#upload-appending-example}

A) The following example shows an upload append request. The client transfers the next 3456789 bytes at an offset of 20000000 and does not indicate that the upload is then completed. The server generates one interim response, when the offset reached 21728394 bytes, and finally acknowledges the new offset:

~~~ http-message
PATCH /upload/37a504d87 HTTP/1.1
Host: example.com
Upload-Complete: ?0
Upload-Offset: 20000000
Content-Length: 3456789
Content-Type: application/partial-upload

[content (3456789 bytes)]
~~~

~~~ http-message
HTTP/1.1 104 Upload Resumption Supported
Upload-Offset: 21728394

HTTP/1.1 204 No Content
Upload-Complete: ?0
~~~

B) The following example shows an upload append, where the client transfers the remaining 4567890 bytes and completes the upload with a length of 1234567890 bytes. The server processes the uploaded representation and generates the corresponding response, in this example containing extracted metadata:

~~~ http-message
PATCH /upload/d38d6ffe8 HTTP/1.1
Host: example.com
Upload-Complete: ?1
Upload-Offset: 1230000000
Content-Length: 4567890
Content-Type: application/partial-upload

[content (4567890 bytes)]
~~~

~~~ http-message
HTTP/1.1 200 OK
Upload-Complete: ?1
Content-Type: application/json

{
  "metadata": {
    [...]
  }
}
~~~

# Upload Cancellation {#upload-cancellation}

## Client Behavior

If the client wants to cancel the upload, it can send a `DELETE` request to the upload resource. Doing so is an indication that the client is no longer interested in continuing the upload, and that the server can release any resources associated with it.

## Server Behavior

Upon receiving a `DELETE` request, the server SHOULD deactivate the upload resource.

The server SHOULD terminate any in-flight requests to the upload resource before sending the response by abruptly terminating their HTTP connection(s) or stream(s), as described in {{concurrency}}.

The server SHOULD NOT generate a response with a `3xx (Redirection)` status code because the upload resource's URI is expected to remain the same for the lifetime of the upload.

## Example {#upload-cancellation-example}

The following example shows an upload cancellation:

~~~ http-message
DELETE /upload/5688a431c HTTP/1.1
Host: example.com
~~~

~~~ http-message
HTTP/1.1 204 No Content
~~~

# Concurrency

This document does not support parallel requests that transfer representation data to the same upload resource. The client MUST NOT send an upload append request ({{upload-appending}}) while an upload creation request ({{upload-creation}}) or another upload append request for the same upload resource is still in progress.

Even if the client is well-behaved and does not send concurrent requests, network interruptions can occur in such a way that the client considers a request as failed while the server is unaware of the problem and considers the request still ongoing. The client might then try to resume the upload with the best intentions, resulting in concurrent requests from the server's perspective. Therefore, the server MUST take measures to prevent race conditions, data loss, and corruption from concurrent append ({{upload-appending}}) or cancellation ({{upload-cancellation}}) requests to the same upload resource. In addition, the server MUST NOT send outdated information in responses. This means that if a client appends at an offset from a final response ({{upload-offset-hdr}}), the server MUST NOT reject that request for having the wrong offset, unless another append or a cancellation arrived in between.

The RECOMMENDED approach is as follows: If a server receives a new request to retrieve the offset ({{offset-retrieving}}), append representation data ({{upload-appending}}), or cancel the upload ({{upload-cancellation}}) while a previous request for creating the upload ({{upload-creation}}) or appending representation data to the same upload resource is still ongoing, the server SHOULD prevent race conditions, data loss, and corruption by terminating the previous request before processing the new request. Due to network delay and reordering, the server might still be receiving representation data from an ongoing transfer for the same upload resource, which from the client's perspective has failed. Since the client is not allowed to perform multiple transfers for the same upload resource in parallel, the server can assume that the previous attempt has already failed. Therefore, the server MAY abruptly terminate the previous HTTP connection or stream.

Since implementing this approach is not always technically possible or feasible, other measures can be considered as well. A simpler approach is that the server only processes a new request to retrieve the offset ({{offset-retrieving}}), append representation data ({{upload-appending}}), or cancel the upload ({{upload-cancellation}}) once all previous requests have been processed. This effectively implements exclusive access to the upload resource through an access lock. However, since network interruptions can occur in ways that cause the request to hang from the server's perspective, it might take the server significant time to realize the interruption and time out the request. During this period, the client will be unable to access the resource and resume the upload, causing friction for the end users. Therefore, the recommended approach is to terminate previous requests to enable quick resumption of uploads.

# Retry {#retry}

If the client receives a `4xx (Client Error)` or `5xx (Server Error)` response that does not mark the upload as complete ({{upload-complete-hdr}}) when creating the upload resource ({{upload-creation}}) or appending to it ({{upload-appending}}), it can apply the heuristics described below to retry or resume the upload.

- `409 (Conflict)` with the `Upload-Complete` header field set to false: the upload can be resumed with the correct offset ({{upload-offset}}). If no `Upload-Offset` header field is provided, the client SHOULD retrieve the offset ({{offset-retrieving}}) before resuming.
- `413 (Content Too Large)`: the upload can be resumed after applying appropriate limits ({{upload-limits}}).
- `429 (Too Many Requests)`: the request can be retried after an appropriate delay.
- `5xx (Server Error)`: the request can be retried.

If no final response was received at all due to connectivity issues, the client MAY automatically attempt upload resumption by retrieving the current offset ({{offset-retrieving}}).

The client SHOULD limit the number of retries it performs before considering the upload a failure, and SHOULD then cancel the upload ({{upload-cancellation}}) if it can still reach the upload resource.

# Status Code `104 (Upload Resumption Supported)` {#status-code-104}

The `104 (Upload Resumption Supported)` status code can be used for two purposes:

- When responding to requests to create uploads, a 104 interim response can be sent to indicate the resource's support for resumable uploads, as well as the URI and limits of the corresponding upload resource in the `Location` and `Upload-Limit` header fields, respectively (see {{upload-creation}}). This notifies the client early about the ability to resume the upload in case of network interruptions.
- While processing the content of a request to append representation data or create an upload, the server can regularly send 104 interim responses to indicate the current upload progress in the `Upload-Offset` header field (see {{upload-creation}} and {{upload-appending}}). This allows the client to show more accurate progress information about the amount of data processed by the server. In addition, clients can use this information to release representation data that was buffered, knowing that it does not have to be retransmitted.

When creating or appending resumable uploads, the client can generate a `100-continue` expectation ({{Section 10.1.1 of HTTP}}) because it wants an indication that the resource is willing to accept the upload. The client MAY treat a 104 interim response as fulfilling the `100-continue` expectation and start sending the request content. However, the server MUST NOT omit the `100 (Continue)` response because it has sent a 104 interim response.

# Media Type `application/partial-upload` {#media-type-partial-upload}

The `application/partial-upload` media type describes a contiguous block from the representation data to be uploaded to a resource. There is no minimum block size and the block might be empty. The block can be a subset of the representation data, where the start and/or end of the block do not line up with the start and/or end of the representation data respectively.

# Problem Types

## Mismatching Offset

This section defines the "https://iana.org/assignments/http-problem-types#mismatching-upload-offset" problem type {{PROBLEM}}. A server can use this problem type when responding to an upload append request ({{upload-appending}}) to indicate that the `Upload-Offset` header field in the request does not match the upload resource's offset.

Two problem type extension members are defined: the `expected-offset` and `provided-offset` members. Both are non-negative integers. A response using this problem type SHOULD populate both members, with the value of `expected-offset` taken from the upload resource and the value of `provided-offset` taken from the upload append request.

The following example shows a response, where the resource's offset was 12500000, but the client attempted to append at offset 25000000:

~~~ http-message
# NOTE: '\' line wrapping per RFC 8792

HTTP/1.1 409 Conflict
Content-Type: application/problem+json
Upload-Offset: 12500000
Upload-Complete: ?0

{
  "type": "https://iana.org/assignments/http-problem-types#\
    mismatching-upload-offset",
  "title": "offset from request does not match offset of resource",
  "expected-offset": 12500000,
  "provided-offset": 25000000
}
~~~

## Inconsistent Length

This section defines the "https://iana.org/assignments/http-problem-types#inconsistent-upload-length" problem type {{PROBLEM}}. A server can use this problem type when responding to an upload creation ({{upload-creation}}) or upload append request ({{upload-appending}}) to indicate that the request includes inconsistent length values, as described in {{upload-length}}.

The following example shows a response:

~~~ http-message
# NOTE: '\' line wrapping per RFC 8792

HTTP/1.1 400 Bad Request
Content-Type: application/problem+json
Upload-Complete: ?0

{
  "type": "https://iana.org/assignments/http-problem-types#\
    inconsistent-upload-length",
  "title": "inconsistent length values for upload"
}
~~~

# Content Codings

Since the codings listed in the `Content-Encoding` header field are a characteristic of the representation (see {{Section 8.4 of HTTP}}), both the client and the server always compute the values for the `Upload-Offset` and optionally `Upload-Length` header fields on the content coded data (that is, the representation data). Moreover, the content codings are retained throughout the entire upload, meaning that the server is not required to decode the representation data to support resumable uploads. The content codings, if any, are announced in the upload creation request ({{upload-creation}}) and not repeated when appending representation data ({{upload-appending}}).

# Transfer Codings

HTTP/1.1 supports transfer codings ({{Section 6.1 of RFC9112}}). Unlike content codings ({{Section 8.4.1 of HTTP}}), transfer codings are a property of the message, not of the representation. Moreover, transfer codings can be applied in transit (e.g., by proxies). This means that a client does not have to consider the transfer codings to compute the upload offset, while a server is responsible for transfer decoding the message before computing the upload offset. The same applies to the `Upload-Length` header field value. See {{Section 6.2 of RFC9112}} for how the `Content-Length` and `Transfer-Encoding` header fields interact.

# Upload Strategies

The definition of the upload creation request ({{upload-creation}}) provides the client with flexibility to choose whether the representation data is fully or partially transferred in the first request, or if no representation data is included at all. Which behavior is best largely depends on the client's capabilities, its desire to avoid data retransmission, and its knowledge about the resource's support for resumable uploads.

The following subsections describe two typical upload strategies that are suited for common environments. Note that these strategies are never explicitly communicated to the server, and clients are not required to use only one strategy but can mix and adapt them to their needs.

## Optimistic Upload Creation

An "optimistic upload creation" can be used regardless of the client's knowledge about the resource's support for resumable uploads. However, the client needs to be able to process interim responses. An upload creation request then includes the full representation data because the client anticipates that it will be transferred without interruptions or resumed if an interruption occurs.

The benefit of this strategy is that if the upload creation request succeeds, the representation data is transferred in a single request without additional round trips.

A possible drawback is that the client might be unable to resume an upload. If an upload is interrupted before the client receives a `104 (Upload Resumption Supported)` interim response with the upload resource's URI, the client cannot resume that upload due to the missing URI. The interim response might not be received if the interruption happens too early in the message exchange, the target resource of the initial request does not support resumable uploads, the server is not capable of sending the 104 interim response, or an intermediary dropped the interim response. Without a 104 interim response, the client needs to either treat the upload as failed or retry the entire upload creation request if this is allowed by the application.

A client might wait for a limited duration to receive a 104 interim response before starting to transmit the request content. This way, the client can learn about the resource's support for resumable uploads and/or the upload resource's URI. This is conceptually similar to how a client might wait for a `100 (Continue)` interim response (see {{Section 10.1.1 of HTTP}}) before committing to work.

### Upgrading to Resumable Uploads {#upgrading-uploads}

Optimistic upload creation allows clients and servers to automatically upgrade non-resumable uploads to resumable ones. In a non-resumable upload, the representation is transferred in a single request, usually `POST` or `PUT`, without any ability to resume from interruptions. The client can invite the server to upgrade such a request to a resumable upload by adding the `Upload-Complete: ?1` header field to the original request. The `Upload-Length` header field SHOULD be added if the representation's length is known upfront. The request is not changed otherwise.

If the target resource of the initial request supports resumable uploads, the server can create an upload resource and send its URI in a 104 interim response for the client to resume the upload after interruptions. A resource that does not support resumable uploads or does not want to upgrade to a resumable upload for this request ignores the `Upload-Complete: ?1` header field. The transfer then falls back to a non-resumable upload without additional cost.

This upgrade can also be performed transparently by a library or program that acts as an HTTP client by sending requests on behalf of a user. When the user instructs the client to send a non-resumable request, the client can perform the upgrade transparently and handle potential interruptions and resumptions under the hood without involving the user. The last response received by the client is considered the response for the entire upload and needs to be provided to the user.

## Careful Upload Creation

For a "careful upload creation" the client knows that the target resource of the initial request supports resumable uploads and sends an empty upload creation request without including any representation data. Upon successful response reception, the client can use the included upload resource URI to transmit the representation data ({{upload-appending}}) and resume the upload at any stage if an interruption occurs. The response can include the `Upload-Limit` header field, which indicates limits for the rest of the upload ({{upload-limits}}).

The retransmission of representation data or the ultimate upload failure that can happen with an "optimistic upload creation" is therefore avoided at the expense of an additional request that does not carry representation data.

This approach is best suited if the client cannot receive interim responses, e.g., due to a limitation in the provided HTTP interface, or if large representations are transferred where the cost of the additional request is minuscule compared to the effort of transferring the representation itself.

# Incremental Transfer, Processing, and Forwarding {#incremental}

The resumable upload design is most effective when a server processes request message portions as they arrive, which ensures the greatest chance that data is processed before a possible transfer interruption.

To support incremental processing, it is RECOMMENDED that clients send request content incrementally and minimize buffering.

As described in {{INCREMENTAL}}, intermediaries might interfere with the incremental delivery of data to a server. Clients can use the `Incremental` header field defined in {{Section 3 of INCREMENTAL}} to signal their preference for incremental forwarding by intermediaries.

# Request Cancellation {#request-cancellation}

A client or server might want to interrupt an in-flight message transfer intentionally for various reasons (see {{introduction}}). The mechanism to do so depends on the HTTP version in use:

HTTP/1.1:
: close the underlying transport connection ({{Section 9.5 of RFC9112}})

HTTP/2:
: reset the stream ({{Section 6.4 of RFC9113}})

HTTP/3:
: abruptly terminate the request stream ({{Section 4.1.1 of RFC9114}})

Version-specific mechanisms place requirements on clients or servers for carrying out the cancellation. However, for all versions of HTTP, resumable uploads allow the server to process received representation data and expose the upload offset via the upload resource, enabling continuation of the upload after interruption.

# Security Considerations

## Upload Resource URIs {#security-uri}

The upload resource URI is the identifier used for modifying the upload. Without further protection of this URI, an attacker can perform any operation on the upload resource: obtain information about it, append data to it, or cancel it. Each of these requests can also cause a server to terminate an in-flight request from a legitimate client ({{concurrency}}).

To mitigate these risks, the server SHOULD ensure that only authorized clients can access the upload resource. It is also RECOMMENDED that upload resource URIs be hard to guess.

Servers might embed information in the upload resource URI, such as a storage or processing location, to make request routing more efficient. Because the URI is visible to the client and to anyone else who obtains it, servers MUST NOT include information in it that is not intended to be exposed. Routing information could, for instance, be encoded so that only the server can interpret it.

If knowing the upload resource URI is enough to access the upload, the URI is in effect a credential. Like other credentials, it needs to be protected in transit (see {{Section 17.16.1 of HTTP}}). URIs are also often logged or displayed by servers, proxies, and user agents, so the URI can be disclosed to third parties (see {{Section 17.9 of HTTP}}).

## Untrusted Input

Upload creation and upload append requests carry untrusted input; see {{Section 17.3 of HTTP}} and {{Section 17.4 of HTTP}}.

## Content Scanning

Some servers or intermediaries provide scanning of content uploaded by clients. Any scanning mechanism that relies on receiving a complete representation in a single request message can be defeated by resumable uploads because content can be split across multiple messages. Servers or intermediaries wishing to perform content scanning SHOULD consider how resumable uploads can circumvent scanning and take appropriate measures. Possible strategies include waiting for the upload to complete before scanning the entire representation, or disabling resumable uploads.

## Time-of-Check to Time-of-Use

There can be a significant delay between the creation of an upload resource and its completion. Policy decisions or authorization checks performed on the initial request might become outdated or invalid by the time the upload completes. To mitigate vulnerabilities arising from time-of-check to time-of-use (TOCTOU) conditions, the server SHOULD validate that the user is still allowed to perform the requested action before finalizing the upload. This includes, for example, validating access privileges and quota policies associated with the upload resource.

## Resource Exhaustion

Resumable uploads are vulnerable to Slowloris-style attacks {{SLOWLORIS}}. A malicious client can create upload resources and keep them alive by regularly sending `PATCH` requests with no or small content to the upload resources. This could be abused to exhaust server resources by creating and holding open uploads indefinitely with minimal work. Servers SHOULD provide mitigations for Slowloris attacks, such as increasing the maximum number of clients the server will allow, limiting the number of uploads a single client is allowed to make, imposing restrictions on the minimum transfer speed an upload is allowed to have, and restricting the length of time an upload resource can exist.

## Message Size Limits

Uploads performed as a series of appends can be used to upload data up to the `max-size` limit ({{upload-limit-max-size}}), which could be a larger size than a server or intermediary might normally permit in conventional single upload request message content. Servers or intermediaries need to consider that relying solely on message content limits to constrain resources allocated to uploads might not be an effective strategy when using resumable uploads.

## Different Origins {#origin}

The target resource of the initial request ({{upload-creation}}) and the upload resource might have different origins ({{ORIGIN}}). For example, the initial request might be sent to an application server, while the upload resource is hosted by a dedicated storage service.

Clients have to consider this change of origin when following the `Location` header field to the upload resource. Credentials and other per-origin state associated with the target resource of the initial request are not necessarily applicable to the upload resource, and remain scoped to their respective origins. Clients also have to consider that disclosing an upload resource URI to a different origin can leak the capability to read, append to, or cancel the upload.

Because the upload can be completed either by the initial request or by an upload append request, the final response might come from a different origin depending on whether the upload was resumed. To avoid this, the server MAY respond to the request that completes the upload with a `303 (See Other)` status code, redirecting the user agent to the origin of the target resource of the initial request.

# IANA Considerations

## HTTP Fields

IANA is asked to register the following entries in the "Hypertext Transfer Protocol (HTTP) Field Name Registry":

|----------------------|-----------|-----------------|-------------------------------------------|
| Field Name           | Status    | Structured Type |                 Reference                 |
|----------------------|-----------|-----------------|-------------------------------------------|
| Upload-Offset        | permanent | Item            | {{upload-offset-hdr}} of {{&SELF}}        |
| Upload-Complete      | permanent | Item            | {{upload-complete-hdr}} of {{&SELF}}      |
| Upload-Length        | permanent | Item            | {{upload-length-hdr}} of {{&SELF}}        |
| Upload-Limit         | permanent | Dictionary      | {{upload-limit-hdr}} of {{&SELF}}         |
|----------------------|-----------|-----------------|-------------------------------------------|

## HTTP Status Code

IANA is asked to register the following entry in the "Hypertext Transfer Protocol (HTTP) Status Code Registry":

Value:
: 104 (suggested value)

Description:
: Upload Resumption Supported

Specification:
: {{status-code-104}} of {{&SELF}}

## Media Type

IANA is asked to register the following entry in the "Media Types" registry:

Type name:
: application

Subtype name:
: partial-upload

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: binary

Security considerations:
: see {{security-considerations}} of {{&SELF}}

Interoperability considerations:
: N/A

Published specification:
: {{media-type-partial-upload}} of {{&SELF}}

Applications that use this media type:
: Applications that transfer files over unreliable networks or want pausable and resumable uploads.

Fragment identifier considerations:
: N/A

Additional information:

- Deprecated alias names for this type: N/A

- Magic number(s): N/A

- File extension(s): N/A

- Macintosh file type code(s): N/A

- Windows Clipboard Name: N/A

Person and email address to contact for further information:
: See the Authors' Addresses section of this document.

Intended usage:
: COMMON

Restrictions on usage:
: N/A

Author:
: See the Authors' Addresses section of this document.

Change controller:
: IETF

## HTTP Problem Types

IANA is asked to register the following entry in the "HTTP Problem Types" registry:

Type URI:
: https://iana.org/assignments/http-problem-types#mismatching-upload-offset

Title:
: Mismatching Upload Offset

Recommended HTTP status code:
: 409

Reference:
: {{mismatching-offset}} of {{&SELF}}

IANA is asked to register the following entry in the "HTTP Problem Types" registry:

Type URI:
: https://iana.org/assignments/http-problem-types#inconsistent-upload-length

Title:
: Inconsistent Upload Length Values

Recommended HTTP status code:
: 400

Reference:
: {{inconsistent-length}} of {{&SELF}}

--- back

# Changes
{:removeinrfc="true"}

## Since draft-ietf-httpbis-resumable-upload-16
{:numbered="false"}

* Editorial improvements.
* Recommend against relative references in `Location`, `Content-Location`, and `Link` in the response completing an upload append unless they resolve to the same URI.
* Apply the length-exceeded deactivation rule during upload creation as well as append.

## Since draft-ietf-httpbis-resumable-upload-15
{:numbered="false"}

* Clarify that final response after creation doesn't need Upload-Complete.
* Explicitly mention that client can continue after incomplete append.
* Remove recommendation to include Upload-Complete in all responses.
* Include `Upload-Complete: ?0` in `400` responses for missing append headers or inconsistent length.
* Increase the draft interop version.
* Require `Upload-Complete: ?0` on successful incomplete creation responses.

## Since draft-ietf-httpbis-resumable-upload-14
{:numbered="false"}

* State that unknown Structured Fields parameters MUST be ignored.
* Discourage change of upload URLs.
* Append request cannot use different content codings.
* Define ranges for integer values in `Upload-Limit` and problem type members.

## Since draft-ietf-httpbis-resumable-upload-13
{:numbered="false"}

Editorial changes only.

## Since draft-ietf-httpbis-resumable-upload-12
{:numbered="false"}

* Upload-Complete and Upload-Length are no longer required on offset retrieval responses.
* Remove discouragement against sending requests after expiration.
* Clarify how upload offset is inferred from responses.
* Disallow successful responses indicating an incomplete upload when the request indicated completion.
* Describe considerations for the initially targeted resource and the upload resource having different origins.

## Since draft-ietf-httpbis-resumable-upload-11
{:numbered="false"}

* Clear up different responsibilities of server and upload resource.
* Relax recommendations on client handling greater offsets.
* Clarify client behavior for 413 responses.
* Remove Accept-Patch from OPTIONS responses.
* Allow upload creation requests with no content regardless of the `min-append-size` limit.
* Remove nominative languages addressing the lost final response.
* Allow `max-age` limit to decrease as expected.
* Redefine Upload-Complete on the server side.
* Recommend incremental delivery.
* Clarify `min-size` limit and its client behavior.
* Describe `GET` requests against upload resource.
* Replace uses of term "upload length" with "representation's length".
* Include `Upload-Limit` in response to limit violation.
* Clarify that clients might not know limits when starting upload.
* Remove section covering integrity digests.
* Increase the draft interop version.
* Add version-specific details on cancelling in-flight transfers.
* Clarify client retry strategies.

## Since draft-ietf-httpbis-resumable-upload-10
{:numbered="false"}

* Add recommended disposition type for file name indication.

## Since draft-ietf-httpbis-resumable-upload-09
{:numbered="false"}

* Requires Accept-Patch in OPTIONS.
* Add security consideration regarding time-of-check to time-of-use.
* Lift requirement on Upload-Complete for all final responses.
* Relax requirements on limit changes.
* Describe the interaction between 100 and 104 responses.
* Numerous editorial improvements.

## Since draft-ietf-httpbis-resumable-upload-08
{:numbered="false"}

* Clarify definitions of new header fields.
* Make handling of OPTIONS * optional.
* Require server to announce limits using Upload-Limit.
* Require clients to adhere to known limits.
* Rephrase requirements for concurrency handling, focusing on the outcome.
* Remove requirement for 204 status code for DELETE responses.
* Increase the draft interop version.
* Add section about 104 status code.
* Rephrase recommendation for sending information back to client.

## Since draft-ietf-httpbis-resumable-upload-07
{:numbered="false"}

* Clarify server handling when upload length is exceeded.
* Extend security considerations about upload resource URIs, representation metadata, and untrusted inputs.
* Allow clients to retry for appropriate 4xx responses.

## Since draft-ietf-httpbis-resumable-upload-06
{:numbered="false"}

* Minor editorial improvements to introduction and examples.
* Define structured types for new header fields.

## Since draft-ietf-httpbis-resumable-upload-05
{:numbered="false"}

* Increase the draft interop version.
* Numerous editorial changes.
* Rename `expires` limit to `max-age`.
* Require `Upload-Complete`, but not `Upload-Offset` or `Upload-Limit`, for append responses.
* Add problem type for inconsistent length values.
* Reduce use of "file" in favor of "representation".

## Since draft-ietf-httpbis-resumable-upload-04
{:numbered="false"}

* Clarify implications of `Upload-Limit` header.
* Allow client to fetch upload limits upfront via `OPTIONS`.
* Add guidance on upload creation strategy.
* Add `Upload-Length` header to indicate length during creation.
* Describe possible usage of `Want-Repr-Digest`.

## Since draft-ietf-httpbis-resumable-upload-03
{:numbered="false"}

* Add note about `Content-Location` for referring to subsequent resources.
* Require `application/partial-upload` for appending to uploads.
* Explain handling of content and transfer codings.
* Add problem types for mismatching offsets and completed uploads.
* Clarify that completed uploads must not be appended to.
* Describe interaction with Digest Fields from RFC9530.
* Require that upload offset does not decrease over time.
* Add Upload-Limit header field.
* Increase the draft interop version.

## Since draft-ietf-httpbis-resumable-upload-02
{:numbered="false"}

* Add upload progress notifications via informational responses.
* Add security consideration regarding request filtering.
* Explain the use of empty requests for creation uploads and appending.
* Extend security consideration to include resource exhaustion attacks.
* Allow 200 status codes for offset retrieval.
* Increase the draft interop version.

## Since draft-ietf-httpbis-resumable-upload-01
{:numbered="false"}

* Replace Upload-Incomplete header with Upload-Complete.
* Replace terminology about procedures with HTTP resources.
* Increase the draft interop version.

## Since draft-ietf-httpbis-resumable-upload-00
{:numbered="false"}

* Remove Upload-Token and instead use Server-generated upload URL for upload identification.
* Require the Upload-Incomplete header field in Upload Creation Procedure.
* Increase the draft interop version.

## Since draft-tus-httpbis-resumable-uploads-protocol-02
{:numbered="false"}

None

## Since draft-tus-httpbis-resumable-uploads-protocol-01
{:numbered="false"}

* Clarifying backtracking and preventing skipping ahead during the Offset Receiving Procedure.
* Clients auto-retry 404 is no longer allowed.

## Since draft-tus-httpbis-resumable-uploads-protocol-00
{:numbered="false"}

* Split the Upload Transfer Procedure into the Upload Creation Procedure and the Upload Appending Procedure.

# Draft Version Identification
{:removeinrfc="true"}

To assist the development of implementations and interoperability testing while this document is still a draft, an interop version is defined. Implementations of this draft use the interop version to identify the iteration of the draft that they implement. The interop version is bumped for breaking changes.

The current interop version is 11.

Client implementations of draft versions of the protocol MUST send a header field `Upload-Draft-Interop-Version` with the interop version as its value to its requests. The `Upload-Draft-Interop-Version` field value is an Integer.

Server implementations of draft versions of the protocol MUST NOT send a `104 (Upload Resumption Supported)` interim response when the interop version indicated by the `Upload-Draft-Interop-Version` header field in the request is missing or mismatching.

Server implementations of draft versions of the protocol MUST also send a header field `Upload-Draft-Interop-Version` with the interop version as its value to the `104 (Upload Resumption Supported)` interim response.

Client implementations of draft versions of the protocol MUST ignore a `104 (Upload Resumption Supported)` interim response with missing or mismatching interop version indicated by the `Upload-Draft-Interop-Version` header field.

The reason both the client and the server are sending and checking the draft version is to ensure that implementations of the final RFC will not accidentally interop with draft implementations, as they will not check the existence of the `Upload-Draft-Interop-Version` header field.

# Acknowledgments
{:numbered="false"}

This document is based on an Internet-Draft specification written by Jiten Mehta, Stefan Matsson, and the authors of this document.

The [tus v1 protocol](https://tus.io/) is a specification for a resumable file upload protocol over HTTP. It inspired the early design of this protocol. Members of the tus community helped significantly in the process of bringing this work to the IETF.

The authors would like to thank Mark Nottingham for substantive contributions to the text, along with the following in alphabetical order for their thorough reviews of the document:

* Daniel Resnick
* Glenn Strauss
* Grant Gryczan
* Julian Reschke
* Mert Alev
* Mike Bishop
* Roy T. Fielding
* Willy Tarreau

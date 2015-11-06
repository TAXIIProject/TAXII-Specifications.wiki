Please note that everything on this page is a work in progress and subject to change. This page exists to discuss potential changes for a future revision of TAXII. The goal is to come up with an idea that is relatively concrete and could form the basis for a new revision of TAXII. The goal is not to come up with a complete specification. The wording on this page should be declarative (e.g, "Change this"), and a reader should interpret these statements as **potential** changes.

Note that the genesis of this page is here: https://github.com/TAXIIProject/TAXII-Specifications/issues/74

### Tenets
* Simplify where possible
*     Look at message cleanup and reducing the number of different message types. 
* Look at adopting HTTP GET/PUT syntax
* Look at ways of adding a REST API to TAXII that could be bound to say https://somesite.com/taxii/api
* Make TAXII easier to implement in code
* Make TAXII more performant

### Changes from TAXII 1.1
This section contains proposed changes. Each change should have for/against reasoning.

* More tightly bind TAXII to HTTP/HTTPS
 * For: Be able to take advantage of native HTTP/HTTPS features (e.g., `HTTP Options`) in the design of TAXII.
 * Against: This may limit or hinder future work in to a binary version or exploring other protocol bindings.
* Remove the notion of TAXII Service in favor of just "TAXII". This means that all TAXII messages would be sent to a single URL. This also means that "Data Collection" would become a more prominent vocabulary item.
 * For: In revisiting the idea of a TAXII Service, there's no concrete reason why TAXII Service should be a distinct concept. Instead, it seems reasonable that there is just a single URL for "TAXII" that handles all TAXII Message Exchanges. Removing the services on the front end does not mean individual services will be removed on the back end, think of the way Postfix is designed as an MTA. 
 * Against: (No arguments yet)
* Allow DNS discovery of TAXII, perhaps by using a TXT record
 * For: Allows TAXII endpoints to be discovered deterministically
 * Against If this was viewed as the primary or official method, certain organizations may have issues with that (although this doesn't need to be made mandatory - just allows Orgs to be 'more discoverable').
* Use `HTTP Options` as the TAXII entry point. For a particular TAXII Server's TAXII URL, send an `HTTP Options` request to learn about that resource. This would subsume Discovery Request and Collection Information Request.
 * For: A native HTTP mechanism for discovering capabilities.
 * Against: HTTP Options aren't cacheable. https://www.mnot.net/blog/2012/10/29/NO_OPTIONS. Also may require web servers used to be recompiled to include modifications to HTTP OPTIONS. 

### HTTP Options
An HTTP Options request could look like this:
```http
OPTIONS http://www.example.com/taxii/ HTTP/1.1
<request headers here>
```
The response could look like this (Note that the response is format agnostic. The format - JSON/XML - would be a thing to discuss later on):
```
HTTP/1.1 200 OK
Content-Type: Some_Value_Indicating_A_TAXII_Options_Response
<response headers here>

supported_taxii_versions: urn:taxii.mitre.org:services:2.0
supported_message_encodings: urn:taxii.mitre.org:message:json:2.0, 
                             urn:taxii.mitre.org:message:xml:2.0
collections: 
    name: IP-Watch-List
    available: True
    type: FEED
    can_poll: True  # To poll, submit a poll request to the same URL
    can_push: True # To push, submit an inbox message to the same URL
    can_subscribe: True # To subscribe, submit a subscription request to the same URL
    content_encodings: urn:stix.mitre.org:json:1.0

    name: URL-Watch-List
    available: True
    type: FEED
    can_poll: True  # To poll, submit a poll request to the same URL
    can_push: True # To push, submit an inbox message to the same URL
    can_subscribe: True # To subscribe, submit a subscription request to the same URL
    content_encodings: urn:stix.mitre.org:json:1.0
```

Backward compatible TAXII implementations could listen for TAXII 1.1 and TAXII 1.0 Discovery Requests on the same URL, and those requests would be distinguished by the presence of X-TAXII-Headers.

-- THIS IS A TEST EDIT --
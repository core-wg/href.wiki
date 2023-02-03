In CoAP implementation APIs, URIs and/or lists of CoAP Options that carry a URI are used.
This Wiki is intended to collect some information about this aspect.

Unstructured collection of examples:

* [aiocoap](https://aiocoap.readthedocs.io/) and [coap-handler-implementations](https://crates.io/crates/coap-handler-implementations) both take paths of resources as lists of text strings (e.g implementing a `/sensors/temp/` would be expressed as `["sensors", "temp", ""]`).
* [libcoap](https://libcoap.net) represents URIs as data structure [coap_uri_t](https://libcoap.net/doc/reference/4.3.1/structcoap__uri__t.html). [Helper functions](https://libcoap.net/doc/reference/4.3.1/group__uri__parse.html) exist to create this data structure from a string, and to retrieve query and path as strings from a request PDU.
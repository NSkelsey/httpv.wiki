The Web Resource Signature (WRS) Extension
====
####Status of This Project
This specification along with the attached implementation was written to satisfy the final project requirements for CS6161 Analysis of Algorithms, a course taught by Gabe Robins at the University of Virginia. The current implementation is experimental in nature and should be treated as such. The project is now dormant, if you have anything to say feel free to email me at nskelsey at gmail or open an issue on Github.

####Abstract
This document specifies version 0.1 of the WRS extension. 
The WRS extension provides authentication of resources served over HTTP or HTTPS. 
The extension lets a client and all future viewers of the session between a client and server verify the authenticity of data provided by the server during that session. 

####Contents
1. [Introduction] 
2. [URI Schemes]
3. [The HTTP Transaction]
  1. [The HTTPV Request]
  2. [The HTTPV Response]
  3. [The Transaction Bundle]
4. [The Signature Algorithm]
5. [Limitations]
6. [Digital Commitments]
7. [Conclusion]

####Introduction
The goal of the WRS extension is to create audit able resources served over the web. The extension specifies how an HTTP transaction is signed by a server and verified by a client. This form of authentication is different than the form provided [TLS] because it generates proofs that can be evaluated by third parties. The WRS extension therefore requires voluntary participation of servers and a separate publicly known signing key for each server.

The extension uses digital signatures to assert the integrity and authenticity of a resource served to a potentially untrustworthy client. Claims of resources providing inaccurate data can provably shown to be false. A signature generated over the resource behind a URL, creates a responsible party for that resource. If that resource were to ever be subtly changed or removed, stored sessions could be used by a third party to prove that the resource changed. 


At its core, WRS is an extension to HTTP that works by manipulating headers. These headers along with the contents of an HTTP request-response pair forms the content of what a server will sign. This signature along with the entire transaction can then be stored for safe keeping and re-verified by a client or a third party as needed. The exact format of the content that is signed is specified in Section 3.3. 

This extension requires a PKI, but is too complicated to try and develop a public key infrastructure to distribute server public keys in this document. The problem of distributing these signature keys will be as a problem for the reader to ponder. However, given recent develops in distributed databases it may be possible to avoid the certificate authority system specified in [rfc5208]. This is discussed briefly in Section 6.

####URI Schemes
In order to preserve compatibility with http and promote the extensions use I am claiming (in an unofficial way of course) the URI Schemes `httpv` and `httpsv` to indicate a WRS extended resource served either by HTTP or HTTPS. WRS is backwards compatible with HTTP 1.1 meaning any server hosting httpv is implicitly hosting resources over http. However, implementations can optionally enforce strict compliance with WRS 0.1 and drop http support. 

As of this writing there is only one host on the Internet serving either scheme. The endpoints are:

```
httpv://ahimsa.io:1070/api

httpsv://ahimsa.io:1075/api
```

However, since WRS is a backwards compatible extension both endpoints are still accessible via http and https respectively.

```
http://ahimsa.io:1070/api

https://ahimsa.io:1075/api
```
The server will still sign the http transaction, but most HTTP implementation will not record the entire transaction and thus the signature cannot be verified.

####The HTTP Transaction
This extension generates verifiable endpoints for transactions that only have one request and one response. The request to the server MUST be a `GET` with an empty body. Supporting `POST` requests may be useful in the future but it is unsupported as of now.

The servers response to that `GET` is the canonical one. This is a response containing data produced by the server after processing the Request-URI. More details on the specific can be found [here](http://tools.ietf.org/html/rfc2616#section-9.3).

Once the WRS enabled server processes the Request-URI then the server will proceed with signing the transaction only if processing the URI did not produce an error. The signature algorithm requires that the entire request and response be in memory and available before it can be completed. 

The goal of using a single transaction is to produce a bundle of data from both the client's request and the server's response for the server to sign. This is done to ensure that the signature is tied to a particular URI accessed in the clients parameterized way. The servers response is randomized to prevent an attacker from deterministically controlling the input to the signature.

An overview of the transaction is shown in Figure 1.
![Httpv Convo; fig 1](http://i.imgur.com/9dCCh7Y.png)

Figure 1.

#####The HTTPV Request
The only difference between a httpv and an http request is the addition of one header. This header is `Httpv-Ver: 0.1` and it should be included as the last header of the request. All other attributes are kept standard. A strict HTTPV server MUST respond with a `700 Bad Protocol` if that header is not present.

If an HTTPV server wishes to preserve backwards compatibility it can ignore the header requirement and add it to the request object used in the signing bundle. 

#####The HTTPV Response
The HTTPV response has several headers which must be present. Other than the addition of custom headers the response back to the client is standard HTTP.

`Httpv-Ver: <string>`

The version of WRS the server is running.

`Httpv-Ts: <int>`

This is the servers UNIX timestamp in seconds since 00:00 Jan 1 1970. 

`Httpv-N: <base64>`

This is the servers nonce encoded as a base64. It is a 32 byte field.

`Httpv-Sig: <base64>`

This is the servers signature of the transaction. It is about 50 bytes.

#####The Transaction Bundle

When the server is ready to sign the entire transaction it must bundle the request and response together. For efficiency reasons the entire bundle is not signed, but instead the hash of the bundle is signed. This hash then sign process requires that the bundle computed by the client and the server be exactly identical.

This means that any sort of proxy that modifies the contents, or headers of the request or response will change the hash resulting in a failed signature verification. 

The bundle is arranged simply. The order is:
```
Request
Request Headers
Request Body
<lf>
Response
Response Headers
Response Body
```
It would make sense to define a formal structure for this bundle, but currently you should refer to the [code](https://github.com/NSkelsey/httpv/blob/master/common.go#L206) for the exact layout.

####The Signature Algorithm
With a bundle arranged, it must be hashed and then signed using an asymmetric key. Once generated the signature is converted to base64 and then added to the response headers as `Httpv-Sig`. Note that the `Httpv-Sig` header is the only datum left out of the transaction bundle.

Version 0.1 uses the sha256 hashing algorithm defined by [NIST](http://csrc.nist.gov/publications/fips/fips180-4/fips-180-4.pdf). 
The Signature Algorithm is the Elliptic Curve Digital Signature Algorithm over the Koblitz curve secp256k1 defined in [SEC2](http://perso.univ-rennes1.fr/sylvain.duquesne/master/standards/sec2_final.pdf). 

#####Signing
The signature is thus:

`ecdsa_sign(secp256k1, privateKey, sha256(transaction_bundle))`

#####Verifying
Verification is then:

`ecdsa_verify(secp256k1, publicKey, sha256(transaction_bundle))`


The signature is encoded and decoded from the response according to the Distinguished Encoding Rules (DER). This is a standardized format. More details live [here](https://en.wikipedia.org/wiki/X.690).

#### Limitations
The current implementation of WRS has several limitations: it is slower than http, no method of distributing public keys was suggested or implemented, and signature expiry is not addressed by the protocol in any meaningful way.

If an httpv server is acting as a proxy for an upstream server than it will be measurably slower than a standard reverse proxy server. The entire round trip to the upstream server must be completed before any data can be written to the client, because the httpv proxy server must sign the upstream's response before forwarding it on to the client. While this is a potential bottleneck for high load servers, httpv servers should not be used in the same way http servers are used. 

Since every httpv session requires a key pair for the client to verify the servers response, the extension without a key distribution mechanism is effectively useless. The kind of PKI that is required could function similarly to the CA system used for https. However, due to the extensive problems with trusted third parties being untrustworthy hopefully another approach will emerge.

####[Digital Commitments]

While no good solution currently exists for public key revocation (see the [x509 rfcs](https://tools.ietf.org/html/rfc6818) to see what I am talking about), distributed append only databases seem to be an excellent distribution and revocation mechanism for public keys. Additionally, an append only public databases also give signature schemes a powerful notion that is similar to the notion of forward secrecy used by modern asymmetric encryption schemes. 

Consider a proactive implementation of WRS that commits the hash of every bundle it signs to one of these databases in real-time. If that signing key is ever stolen, the attacker cannot generate signatures on data that is timestamped in the past. To do this he would need to also have a method of compromising the append-only database to add his new fake hash to the immutable history of stored commitments. Therefore generating a fake signature at some point in the past is just as hard as adding any arbitrary commitment to the database at that point in time.

####[Conclusion]

The WRS extension is intended for verification of URI based resources served over http. It is by definition slower and more cumbersome than plain http. However, there are compelling use cases that have motivated this work. When an effective and distributed PKI is implemented I hypothesize that protocols such as this one will come in to common use.

[Introduction]:#introduction
[URI Schemes]:#uri-schemes
[The HTTP Transaction]:#the-http-transaction
[The HTTPV Request]:#the-httpv-request
[The HTTPV Response]:#the-httpv-response
[The Transaction Bundle]:#the-transaction-bundle
[The Signature Algorithm]:#the-signature-algorithm
[Limitations]:#limitations
[Conclusion]:#conclusion
[Digital Commitments]:#digital-commitments

[TLS]:http://tools.ietf.org/html/rfc5246
[rfc5208]:http://tools.ietf.org/html/rfc5280
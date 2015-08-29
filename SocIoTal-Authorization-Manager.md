The SocIoTal access control system is designed as a combination of different authorization technologies and tools in order to enable a suitable solution for IoT environments. Such system is based on the use of XACML access control policies, which are employed to generate authorization credentials in the form of capability tokens. Then, such tokens are used by smart objects to get access to services being provided by other IoT entities. 

The SocIoTal Authorization Manager scenario consists of four main entities:
    * _Capability Client_. It is a CoAP-DTLS client y, which is intended to making request to the Capability Manager to obtain capability tokens, which are used to get access to resources hosted by other devices.

## Interactions description
Taking into account the core entities of the process, the basic flow of the SocIoTal Authorization Manager is as follows:
1. The Capability Client issues a CoAP request over DTLS to the Capability Manager. The CoAP request from the Capability Client contains the resource and action, for which it wants a capability token. 

1. During the DTLS exchange, the Capability Manager gets a set of attributes from the Capability Client, which are contained in his X.509 certificate.

1. Then, the Capability Manager builds a JSON-encoded XACML request making use of the resource, action contained within the CoAP request, as well as subject attributes within the Capability Client’s certificate.

1. The Capability Manager makes a HTTP request to the Policy Decision Point, in which the XACML request is attached as body of the HTTP request. 

1. The Policy Decision Point evaluates the XACML request against it XACML authorization policies, and performs an authorization decision

1. The Capability Manager obtains an authorization decision from the Policy Decision Point. In case of a "Permit" decision, a capability token is generated for the action and resource specified, and delivered to the Capability Client. This token is sent to the Capability Client within the payload of a CoAP response with 2.05 Code (Content). Otherwise, a CoAP response with 4.01 Code (Unauthorized) is sent, with the reason contained in the payload of it.

It should be noticed the previous stage is only required in case the Capability Client does not possess a capability token for the resource and action specified. Regarding the use of capability tokens to get access a target device, that is, a Capability Verifier, the main flow is:

1. The Capability Client issues a CoAP request over DTLS to the Capability Verifier. The CoAP request from the Capability Client contains the resource and action, as well as the capability token previously obtained.
1. Then, the Capability Verifier carries out the evaluation process, previously describe and generates a CoAP response accordingly


### Capability Client
  
To make use of the library, in the SocIoTal repository there is a README file  with the different steps that are required. Below, a summary of such steps is also provided:
•	Firstly, it is necessary to put the CapabilityClient_config.txt file accessible to your application. This file contains two configuration parameters:
•	capability_tokens_folder. The path to the folder where the capability tokens will be stored
•	certs  . It contains the cryptographic material required for secure communications through CoAPS (and HTTPS), containing certificates that are currently used as examples. 

•	To use the library in your application, it is required to import the libs folder  that is provided in the repository

•	Two examples of Capability Clients are also provided in the repository for tests

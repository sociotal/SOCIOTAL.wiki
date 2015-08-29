The SocIoTal access control system is designed as a combination of different authorization technologies and tools in order to enable a suitable solution for IoT environments. Such system is based on the use of XACML access control policies, which are employed to generate authorization credentials in the form of capability tokens. Then, such tokens are used by smart objects to get access to services being provided by other IoT entities. 

The SocIoTal Authorization Manager scenario consists of four main entities:

* **Capability Client**. It is a CoAP-DTLS client y, which is intended to making request to the Capability Manager to obtain capability tokens, which are used to get access to resources hosted by other devices.
* **Capability Verifier**. It is a CoAP-DTLS server library receiving access requests from Capability Clients. Such access requests contain a capability token, which is evaluated by the Capability Verifier in order to deny or grant the requesting action. 
* **Capability Manager**. It is a CoAP-DTLS server accepting requests for capability tokens  generation. It will be accesible at 155.54.210.166:5684 Additionally, this entity acts as a HTTP client requesting authorization decisions to the Policy Decision Point.
* **Policy Decision Point (PDP)**. It is a HTTP server (listening at http://155.54.210.166:8080) based on XACML and node.js. It accepts JSON-encoded XACML requests, which are attached into HTTP requests within the body. The PDP is contacted by the Capability Manager before generating a capability token for the Capability Client.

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
  
To make use of the Capability Client library, below, a summary of such steps is also provided:
* Firstly, it is necessary to put the CapabilityClient_config.txt file accessible to your application. This file contains two configuration parameters:
    * capability_tokens_folder. The path to the folder where the capability tokens will be stored.
    * certs. It contains the cryptographic material required for secure communications through CoAPS (and HTTPS), containing certificates that are currently used as examples. 

* To use the library in your application, it is required to import the libs folder that is provided in the repository

### Examples
#### Example of use
	File sdcard = Environment.getExternalStorageDirectory();
	File file = new File(sdcard,"CapabilityClient_config.txt");

	CoAPSCapabilityClient cc = new CoAPSCapabilityClient(file.getAbsolutePath());

	CapabilityToken ct = cc.ownToken("GET", "coap://localhost:5684/bubbleA");

	File keystore = new File ("resources/umu.bks");

	if (ct == null || !cc.tokenIsValid(ct))
		ct = cc.requestCapabilityToken(
                        keystore, 
                        "GET",
                        “coap://localhost:5684/bubbleA”,
                        "155.54.210.166");

        else{
                cc.getAccess(
                        ct, 
                        keystore, 
                        "GET",
                        "coap://localhost:5684/bubbleA", 
                        null);
        }

#### Capability Token example
`    {
        "id": "cvv96ql9ju6bj6m27u68j32a4n",
        "ii": 1436955119,
        "is": "capabilitymanager@um.es",
        "su": "QKkWEGvhwkn4wubbkASz6DT04ukliJbOXkDGCcqCLdk=TX+91sWv/3eZP5fwjO7wv0x4+FD6uRtOcBRGLwjkWCo=",
        "de": "http://193.144.201.50:3500",
  "si": "MEUCIQDZGjJoZLY5TIajlSdGmOoxrE6fcJt0oGfUE9YEMSWPLwIgTzgDydsxe52UmX8oON5BSJYsr2Rw2GXVh53lTOqDbTA=",
  "ar": [
    {
      "ac": "GET",
      "re": "/SocIoTal_CM_REST_V2/NGSI10_API/queryContext/SocIoTal:SAN:WeatherStation:Dev_001"
    }
  ],
  "nb": 1436955119,
  "na": 1436955219
}
`

* **Policy Administration Point (PAP)**. It is the entity responsible for managing the access control policies. It provides the functionality so users can define XACML policies in user-friendly way. The PAP has a GUI to facilitate the generation of XACML policies, and uses the UMU XACML Policy Editor ([http://sourceforge.net/projects/umu-xacmleditor/](http://sourceforge.net/projects/umu-xacmleditor/)). 
http://155.54.210.166/XACML-WebPAP
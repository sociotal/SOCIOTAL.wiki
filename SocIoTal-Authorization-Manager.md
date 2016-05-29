The SocIoTal access control system is designed as a combination of different authorization technologies and tools in order to enable a suitable solution for IoT environments. Such system is based on the use of XACML access control policies, which are employed to generate authorization credentials in the form of capability tokens. Then, such tokens are used by smart objects to get access to services being provided by other IoT entities. 

The SocIoTal Authorization scenario consists of four main entities:

* **Capability Client**. It is a HTTPS client, which is intended to making request to the Capability Manager to obtain capability tokens, which are used to get access to resources hosted by other devices.
* **Capability Verifier**. It is a HTTPS server library receiving access requests from Capability Clients. Such access requests contain a capability token, which is evaluated by the Capability Verifier in order to deny or grant the requesting action. 
* **Capability Manager**. It is a HTTPS server accepting requests for capability tokens generation. Additionally, this entity acts as a HTTP client requesting authorization decisions to the Policy Decision Point.
* **Policy Decision Point (PDP)**. It is a HTTP server based on XACML and node.js. It accepts JSON-encoded XACML requests, which are attached into HTTP requests within the body. The PDP is contacted by the Capability Manager before generating a capability token for the Capability Client.
* **Policy Administration Point (PAP)**.
It is the entity responsible for managing the access control policies. It provides the functionality so users can define XACML policies in user-friendly way. The PAP has a GUI to facilitate the generation of XACML policies. 

The PAP allows to generate Policies specifying subjects, resources and actions. Once the Subjects, the resources and their associated actions are defined, the policies can be defined. Afther that, the policies are saved, to define the policies and then the Apply button is used to generate the policy file. Once the policies are saved, a request can be made to the PDP which has the location of the policies set up, and the request is evaluated. The request sent is in JSON format. This allows a less verbose representation of the information and brings an improvement in terms of processing as well. If successfully resolved the PDP will return a response in the form of {“Result”:”Permit”}. The PDP can be set as web service to access by the Policy Enforcement Point. This is currently the case, as we receive an HTTP request with the XACML Request as payload and receive the response. 

## Interactions description
Taking into account the core entities of the process, the basic flow of the SocIoTal Authorization Manager is as follows:
1. The Capability Client issues a HTTPS request to the Capability Manager. This request from the Capability Client contains the resource and NGSI action, for which it wants a capability token. 

1. The Capability Manager authenticates the client and it obtains the User ID from her certificate. This ID is used to make a request to the Keyrock IdM obtaining the identity attributes that are associated to such client.

1. Then, the Capability Manager builds a JSON-encoded XACML request making use of the resource, action contained within the CoAP request, as well as subject attributes within the Capability Client’s certificate.

1. The Capability Manager makes a HTTP request to the Policy Decision Point, in which the XACML request is attached as body of the HTTP request. 

1. The Policy Decision Point evaluates the XACML request against it XACML authorization policies, and performs an authorization decision

1. The Capability Manager obtains an authorization decision from the Policy Decision Point. In case of a "Permit" decision, a capability token is generated for the action and resource specified, and delivered to the Capability Client. This token is sent to the Capability Client within the payload of a CoAP response with 2.05 Code (Content). Otherwise, a CoAP response with 4.01 Code (Unauthorized) is sent, with the reason contained in the payload of it.

It should be noticed the previous stage is only required in case the Capability Client does not possess a capability token for the resource and action specified. Regarding the use of capability tokens to get access a target device, that is, a Capability Verifier, the main flow is:

1. The Capability Client issues a CoAP request over DTLS to the Capability Verifier. The CoAP request from the Capability Client contains the resource and action, as well as the capability token previously obtained.
1. Then, the Capability Verifier carries out the evaluation process, previously describe and generates a CoAP response accordingly

### Capability Client library
  
To make use of the Capability Client library, below, a summary of such steps is also provided:
* Firstly, it is necessary to put the CapabilityClient_config.txt file accessible to your application. This file contains two configuration parameters:
    * capability_tokens_folder. The path to the folder where the capability tokens will be stored.
    * certs. It contains the cryptographic material required for secure communications through CoAPS (and HTTPS), containing certificates that are currently used as examples. 

* To use the library in your application, it is required to import the libs folder that is provided in the repository

Below, a summary of the Capability Client API is provided. 
* CapabilityToken **ownToken**(String coap_http_method, String resource_uri). This method checks if the capability client already has a capability token for the action and resource being specified.

* CapabilityToken **requestCapabilityToken**(File keystore, String coap_http_method, String resource_uri, String ipCapabilityManager). It requests a capability token for a specific action and resource to the Capability Manager.

* CapabilityToken **requestCapabilityToken**(String keystore, String coap_http_method, String resource_uri, String ipCapabilityManager). It requests a capability token for a specific action and resource to the Capability Manager.

* boolean **tokenIsValid**(CapabilityToken capability_token). This method checks if a capability token is valid (if it is no expired)

* String **getAccess**(CapabilityToken token, File keystore, String coap_http_method, String resource_uri, String payload). It makes a CoAP request to perform a specific action on a particular resource, by making use of capability token. It returns the payload of the response received from the Capability Verifier component.

* String **getAccess**(CapabilityToken token, String keystore, String coap_http_method, String resource_uri, String payload). It makes a CoAPS request to perform a specific action on a particular resource, by making use of capability token t returns the payload of the response received from the Capability Verifier component.

#### Examples
##### Capability Client example
package org.umu.https.capabilityclient.tests;


import java.security.NoSuchProviderException;
import java.security.UnrecoverableKeyException;


import org.umu.https.capability.CapabilityToken;
import org.umu.https.capabilityclient.HTTPSCapabilityClient;
import org.umu.https.capabilityclient.Settings;
import org.umu.https.contextmanager.client.HTTPSContextManagerClient;
import org.umu.https.contextmanager.client.NGSI_ACTION;

import es.um.security.idm.tokens.Token;
import es.um.security.idm.user.IdMUser;
import es.um.security.idm.user.IdMUserException;
import es.um.security.idm.user.implementation.KeyRockIdMUserClient;
import es.um.security.utilities.Protocols;


//import es.um.security.idm.tokens.Token;

public class HTTPSCapabilityClientAndroidTest {
	private static final String CONTEXT_MANAGER_ADDRESS_NGSI9 = "https://193.144.201.50:3571/SocIoTal_CM_REST_V3/NGSI9_API/";
	private static final String CONTEXT_MANAGER_ADDRESS_NGSI10 = "https://193.144.201.50:3571/SocIoTal_CM_REST_V3/NGSI10_API/";
	private static final String CONTEXT_MANAGER_ADDRESS_EXTENDED = "https://193.144.201.50:3571/SocIoTal_CM_REST_V3/EXTENDED/";


	private static final String CERTS_FOLDER = "certs_sociotal/";
	private static final String KEYSTORE_FILE = null;
	private static final String CAPABILITY_TOKENS_FOLDER = "capability_tokens/";	
	private static final String [] TRUSTEDCERTS = {"ca.cer", "UniversidaddeCantabria.cer", "UC.crt"};
	private static final String KEYSTORE_PASSWORD = null;
	private final static String CAPABILITY_MANAGER_ADDRESS = "https://sociotal.inf.um.es:8443/CapabilityManagerServlet/CapabilityManager";
	
	private final static boolean CERTAUTHENTICATION = false;

	private final static boolean USEDELEGATION = false;

	public static void main(String[] args) throws InterruptedException, UnrecoverableKeyException, NoSuchProviderException {
		String client_id = "jorge";
		String client_password = "jorgepass";

		Token auth_token = null;
		try {
			IdMUser identityManagerUSer = new KeyRockIdMUserClient(Protocols.HTTPS, null, "sociotalkeyrock.inf.um.es", "443");
			auth_token = identityManagerUSer.authenticateById(client_id, client_password);
		} catch (IdMUserException e1) {
			// TODO Auto-generated catch block
			e1.printStackTrace();
		}
		String token_id = auth_token.getToken_id();

		System.out.println(token_id);
		Settings settings = new Settings(KEYSTORE_FILE, CERTS_FOLDER, TRUSTEDCERTS, CAPABILITY_TOKENS_FOLDER, 
				KEYSTORE_PASSWORD, CERTAUTHENTICATION, USEDELEGATION);

		HTTPSCapabilityClient cc = new HTTPSCapabilityClient(settings);


		CapabilityToken ct = cc.ownToken(NGSI_ACTION.QUERY_CONTEXT_BY_ID, "*");

		if (ct == null || !ct.tokenIsValid()){
			System.out.println("Requesting Capability token...");
			ct = cc.requestCapabilityToken(	client_id,
					token_id,
					NGSI_ACTION.QUERY_CONTEXT_BY_ID, 
					"*", 
					CAPABILITY_MANAGER_ADDRESS);
			if (ct!=null)
				System.out.println("Capability token received: " + ct.toString());
			else 
				System.out.println("Capability token could not be obtained");
		}
		else{

			String payload = null;
			System.out.println("Trying to get access to the Context Manager...");
			String action = CONTEXT_MANAGER_ADDRESS_EXTENDED + NGSI_ACTION.QUERY_CONTEXT_BY_ID.getValue()+ "/SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_001";

			settings = new Settings(KEYSTORE_FILE, CERTS_FOLDER, TRUSTEDCERTS, CAPABILITY_TOKENS_FOLDER, 
					KEYSTORE_PASSWORD, CERTAUTHENTICATION, USEDELEGATION);

			HTTPSContextManagerClient httpsCMclient = new HTTPSContextManagerClient(settings);

			String response = httpsCMclient.getAccess(ct, action, payload, client_id, token_id, null);
			System.out.println("RESPONSE: " + response);
		}
	}
}



##### Capability Token example
    {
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

In addition, for the sake of clarity, a brief description of each field is provided:
* **Identifier** (id). This field is used to unequivocally identify a capability token. A random or pseudorandom technique will be employed by the issuer to ensure this identifier is unique.
* **Issued-time** (ii). It identifies the time at which the token was issued as the number of seconds from 1970-01-01T0:0:0Z.
* **Issuer**(is). The entity that issued the token and, therefore, the signer of it.
* **Subject**(su). It makes reference to the subject’s public key to which the rights from the token are granted. 
* **Device**(de). It is a URI used to unequivocally identify the device to which the token applies.
* **Signature**(si). It carries the digital signature (ECDSA) of the token encoded through Base64.
* **Access Rights** (ar). This field represents the set of rights that the issuer has granted to the subject.
   * **Action**(ac). Its purpose is to identify a specific granted action. Its value makes reference a CoAP/HTTP method (e.g. GET, POST).
   * **Resource**(re). It represents the resource in the device for which the action is granted.
* **Not Before** (nb). The time before which the token must not be accepted. Its value cannot be earlier than the II field and it implies the current time must be after or equal than NB.
* **Not After** (na). It represents the time after which the token must not be accepted.

### Capability Verifier library
The library of the Capability Verifier also provides support for Android devices. It should be noticed that this library contains the functionality of the Capability Verifier entity and Capability Evaluator (see below). That is, on the one hand, it can be used as a Capability Server which receives access requests  with capability tokens, and evaluates this credential. On the other hand, it can be employed for evaluating capability tokens, by making use of the CapabilityEvaluator class.
To make use of the library, below the basic steps are described by making use of the material that have been uploaded to the repository. 

* You have to put the CapabilityServer_config.txt file accessible for the application. This file contains one configuration parameter:
    * certs. It contains the cryptographic material required for secure communications, containing certificates examples.
* To use the library in your application, it is required to import the lib folder  that is provided in the repository

Below, a summary of the Capability Verifier API is provided:

* String **actionInCaseActionNotPermitted**(String action, String resource). Abstract method to specify the process in case the token evaluation result was CapabilityVerifierCode.ACTION_NOT_PERMITTED

* String **actionInCaseAuthorized**(String action, String resource). Abstract method to specify the process in case the token evaluation was successful.

* String **actionInCaseNotValidSignature**(String action, String resource). Abstract method to specify the process in case the token evaluation result was CapabilityVerifierCode.SIGNATURE_NOT_VALID

* String **actionInCaseNotValidToken**(String action, String resource). Abstract method to specify the process in case the token evaluation result was CapabilityVerifierCode.TOKEN_NOT_VALID

* void **initialize**(String[] resources). It initializes the CoAPS Capability Server with a set of resurces


### Capability Evaluator
This class is used by the Capability Verifier to evaluate a capability token. In case you are using your own HTTPS or CoAPS server you can use this library independently. For a description of the API: 

#### Example
`    package org.umu.dcapbac.evaluator;


    import java.io.File;
    import org.umu.capabilityverifier.CoAPSCapabilityServer;
    import android.app.Activity;
    import android.os.AsyncTask;
    import android.os.Environment;
    import android.widget.TextView;

    public class Test extends AsyncTask<String, Void, String>{	
	
	private Activity activity;
	private TextView dataField;
	CoAPSCapabilityServer cv;   
	
	public EnviarMensajes(Activity activity,TextView dataField){
		this.activity = activity;
		this.dataField = dataField;
	}

	protected void onPreExecute(){
	}

	@Override
	protected String doInBackground(String... arg0) {
		try{
			
			File sdcard = Environment.getExternalStorageDirectory();
			File file = new File(sdcard,"CapabilityServer_config.txt");
			cv = new CoAPSCapabilityServer(file.getAbsolutePath()) {
				@Override
				public String actionInCaseNotValidToken(String action, String resource) {
					// TODO Auto-generated method stub
					return "Token is not valid";
				}

				@Override
				public String actionInCaseNotValidSignature(String action, String resource) {
					// TODO Auto-generated method stub
					return "Signature is not valid";
				}

				@Override
				public String actionInCaseAuthorized(String action, String resource) {
					return "You are authorized";
				}

				@Override
				public String actionInCaseActionNotPermitted(String action, String resource) {
					return "Action is not permitted";
				}
			};
			String [] resources = {arg0[0]};
			cv.initialize(resources);
			return "CoAPS Capability server listening requests for service: " + arg0[0];
		}catch(Exception e){
			return new String("Exception: " + e.getMessage());
		}
	}	
    }
`



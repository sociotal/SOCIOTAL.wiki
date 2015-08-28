# SocIoTal Identity Manager

The Identity Management (IdM) system follows a claim-based approach with Attribute Based Credentials (ABC). The IdM relies on the Idemix cryptographic library providing additional means to deal with IoT scenarios where consumers and providers’ can be not only traditional computers, but also smart objects (e.g. smartphones). The IdM endows users and smart objects with means to control and manage their private data in their smartphone, defining partial identities over their whole identity, which is derived from the credential obtained from de Issuer. The usage of partial identities ensures a privacy-preserving solution with minimal disclosure of personal information. Unlike in traditional IdMs, the subject smart object is not redirected to its online Identity Provider (IdP) during the transaction, so that the IdP is not involved when the target device verifies the smart object’s attributes.
 
The IdM is composed of four main components: 

1. [SocIoTal-IdM-Android-Client](#client): It is an android application that allows obtaining Idemix credentials from the Issuer server. It also allows interact with the Verifier server which can validate the partial identity derived from the credential.

2. [SocIoTal-Issuer-Server](#issuer): It is a web application implemented with Java servlets and XML-RPC which allows generating Idemix credentials for clients. Communications are done by https. The client must be authenticated against the Issuer using a valid certificate. The Issuer also support the verification functionality.

3. [SocIoTal-Verifier-Server](#verifier): It is a web application, also implemented with Java servlets and XML-RPC, which is able to validate partial identities presented by the client application.

4. [SocIoTal-IdM-Enabled-Capability Manager](#capmanager): The IdM-Enabled-Capability-Manager is a web application that allows users to obtain capability tokens using their partial identities. In other words, it allows authenticating and demonstrating their attributes by means of Idemix proofs of having a valid credential issued by the Issuer.







## <a name="client"></a> SocIoTal IdM Android Client

The Android app "SocIoTalIdMAndroidClient.apk" as well as the android library can be found in the SocIoTal repository:

This first proof-of-concept android app provides three main functionalities:
 
* Obtain an Idemix credential from the Issuer.
* Validate a partial identity (Idemix proof) derived from the obtained Idemix credential
* Obtain a authz capability token from the capability manager using the partial identity

The application requires a proper certificate signed by the CA. The certificate is used to authenticate the user against the Issuer Server. The communication with the Issuer is done by HTTPs. The app already includes a valid certificate for testing purposes. Notice that the Issuer web container (i.e. Apache Tomcat) is configured to trust the certificate signed by the CA.

Idemix cryptographic library requires the recipient (the client user) to share the same Idemix system parameters and group parameters with the Issuer Server. These parameters are public and accessible by two configuration files. The android client is already configured to read from these two files to perform the cryptographic operations required in the issuance and proving Idemix operations.

SYSTEM_PARAM_LOCATION = "http://sociotal.inf.um.es/idemix/files/sp.xml";

GROUP_PARAM_LOCATION = "http://sociotal.inf.um.es/idemix/files/gp.xml";

The issuer public key location is available at: ISSUER_PUBLIC_KEY_LOCATION = "http://sociotal.inf.um.es/idemix/files/ipk.xml";


The SocIoTal IdM relies on the Idemix cryptographic library v2.3.0. For further information about Idemix and the library, please, refer to: http://www.zurich.ibm.com/idemix/downloads.html


#### Client API 

Developers can take advantage of the java API to provide to their android applications a way of work with partial identities. The API provides two main classes to deal with the main functionalities. The IdemixManager and the CapabilitiyManger

The IdemixManager class allows dealing with main operations. It provides two main methods:

-	issuanceCredential(String credStructLocation, Values values)

-	verifyProof(String proofSpecification, String credentialName)

The CapapabilityManager class provides methods for obtaining a capability token provided the partial identity, i.e. the idemix proof of a particular attributes of an Idemix credential.

-	getCapabilityToken(String proofSpecification, String credentialName, String resource, String action, String device)



Simple usage example in Android:

    

             //Before making any test be sure you have a proper client keystore containing a certificate signed by a CA (which must be trusted by the Issuer Server).
             // Then set the proper values in the Constants class.
             // Nonetheless, the API provides default values for testing purposes targeting to the provided test certificate


                    //Initialize the system properties, the manager, the client and the service
                    IdemixManager.initialize(getApplicationContext());

                    //copy the CA cert and the clientkeystore files from the android raw directory to the sdcard
                    IdemixManager.getInstance().getConfig().copyResourceFileToSdCard(R.raw.ca);
                    IdemixManager.getInstance().getConfig().copyResourceFileToSdCard(R.raw.clientkeystore);


                    XMLRPCSecureClient client = new XMLRPCSecureClient(Constants.ISSUER_END_POINT);
                    IdemixSecureXMLRPCService idemixService = new IdemixSecureXMLRPCService(client);
                    IdemixManager.getInstance().setIdemixService(idemixService);

                    //In the near future entity attributes will be managed in the database and synchronized with the KeyRock IdM,
                    //in the meanwhile you can set entity attributes values of a predefined Java Enum, using the UserData class
                    UserData.NICK_NAME.setValue("jorgebernal");
                    UserData.EMAIL.setValue("email@email.com");



                    //Get Idemix Credential
                    CredentialManager.initialize(getApplicationContext(), IdemixManager.getInstance().getConfig());
                    Values values = CredentialManager.getInstance().getCredentialValues(Constants.USER_CRED_STRUCTURE);
                    Boolean test = IdemixManager.getInstance().issuanceCredential(Constants.USER_CRED_STRUCTURE, values, "cred_test1a.bin");
                    System.out.println("Result from Issuer server: " + test);


                    //Validate Proof of having the credential (full credential values verification)

                    test = IdemixManager.getInstance().verifyProof("http://sociotal.inf.um.es/idemix/files/proofspecuser1.xml", "cred_test1a.bin", "someRandomName");
                    System.out.println("Is valid the credential? " + test);



                    //Get Capability Token
                    CapabilityManager.initialize(getApplicationContext());
                    IdemixManager.getInstance().setServiceURL(Constants.CAP_MANAGER_END_POINT);
                    Object token = CapabilityManager.getInstance().getCapabilityToken("http://sociotal.inf.um.es/idemix/files/proofspecuser1.xml", "someRandomName", "cred_test1a.bin", "humidity", "GET", "device1");
                    System.out.println("the obtained token" + token);










## <a name="issuer"></a>  SocIoTal-Issuer-Server

The Issuer server is a web application implemented with Java servlets and XML-RPC which allows generating Idemix credentials for clients. Communications are done by https. 
The Issuer requires of a Web container like Apache Tomcat. The Tomcat must be configured to trust the CA.
The Issuer server is release as a java war application that has to be deployed in the /webapps folder of the Tomcat server for its installation.

The Issuer is deployed in the University of Murcia http://sociotal.inf.um.es/idemix. It implements an XML-RPC server accessible by HTTPs that can be invoked at https://socital.inf.um.es:8443/idemix/xmlrpc.
The Issuer requires client authentication with a valid certificate signed by the CA.
Idemix provides an XML schema to define the structure of the credential to be issued by the Issuer. During the issuance protocol, the client must specify the particular credential specification that wants to obtain from the Issuer. That is, the identity attributes that are going to be included in the credential issued by the Issuer. The SocIoTal Issuer provides a predefined set of credential specifications, which are available at http://sociotal.inf.um.es/idemix/files/.

The following snipped of code shows an Idemix credential structure example, with 10 identity attributes:
 
    <CredentialStructure xmlns="http://www.zurich.ibm.com/security/idemix/credentialStructure" xsi:schemaLocation="http://www.zurich.ibm.com/security/idemix/credentialStructure ./xsd/CredentialStructure.xsd">
    <References>
        <IssuerPublicKey>http://sociotal.inf.um.es/idemix/files/ipk.xml</IssuerPublicKey>
    </References>
    <Attributes>
        <Attribute issuanceMode="known" name="Id" type="string"/>
        <Attribute issuanceMode="known" name="NickName" type="string"/>
        <Attribute issuanceMode="known" name="FirstName" type="string"/>
        <Attribute issuanceMode="known" name="LastName" type="string"/>
        <Attribute issuanceMode="known" name="NationalIdNumber" type="string"/>
        <Attribute issuanceMode="known" name="Email" type="string"/>
        <Attribute issuanceMode="known" name="Address" type="string"/>
        <Attribute issuanceMode="known" name="PostalCode" type="int"/>
        <Attribute issuanceMode="known" name="Country" type="string"/>
        <Attribute issuanceMode="known" name="PhoneNumber" type="int"/>
    </Attributes>
    <Features/>
    <Implementation>
        <AttributeOrder>
            <Attribute name="Id">1</Attribute>
            <Attribute name="NickName">2</Attribute>
            <Attribute name="FirstName">3</Attribute>
            <Attribute name="LastName">4</Attribute>
            <Attribute name="NationalIdNumber">5</Attribute>
            <Attribute name="Email">6</Attribute>
            <Attribute name="Address">7</Attribute>
            <Attribute name="PostalCode">8</Attribute>
            <Attribute name="Country">9</Attribute>
            <Attribute name="PhoneNumber">10</Attribute>
        </AttributeOrder>
    </Implementation>
     </CredentialStructure>


The values of the user attribute required to be presented against the Issuer are included using the API and must follow the credential structure.

SocIoTal envisages improving the IdM to allow users to get an Idemix credential with identity information defined and stored in an external Identity Provider. In this sense, the Issuer can validate the identity attributes claimed by the client against a trusted Attribute Provider or IdP. Namely, we are considering integrate the SocIoTal IdM Issuer with the Fi-ware IdM. It will allow users registered in the Fi-ware IdM (KeyRock) to obtain credentials with their smartphones, derive partial identities and use them to obtain authorizations tokens used directly against target devices.



#### IdM Issuer API

The Issuer functionality is implemented by the IdemixHandler class, which is in charge of handling the incomings calls received by the IdemixIssuerServlet. It provides two main methods:

-	BigInteger initiateIssueCredential(byte[] values, String credStruct_fn)

Given a credential structure and a set of attributes provided by the client, the Issuer validates that the client satisfices the attribute, if so it generates a nonce that is send back to the client. To validate the client attributes, the current version requires that the client includes the attributes values in its certificate that is signed by the CA.

-	byte[] computeRound2(byte[] message)

It receives as input an Idemix cryptographic message which has been computed previously by the client. Such a message is constructed based on the once obtained previously, the credential structure and the attributes values. 


## <a name="verifier"></a> SocIoTal Verifier Server

The verifier server is a web application based on XML-RPC that allows validating partial identities, i.e. validate Idemix proofs related to an Idemix credential obtained from the Issuer server.
Idemix requires agreeing a particular proof specification, between the client and the Verifier. In other words, both entities must agree on a specific structure of the partial identity, with the attributes from the full credential that are going to be shown and verified in the verification process.
 
The proof specification is described following the Idemix ProofSpec XML schema. The SocIoTal provides a predefined set of credential specifications, which are available at http://sociotal.inf.um.es/idemix/files/. An example of a proof specification for the credential structure defined in Listing 1 is shown in Listing 2. As can be seen the proof specification is linked to a credential structure and contains, among other information, the values of the client attributes which are going to be demonstrated to the Verifier. Proof Specification example for partial structure identity definition:


    <ProofSpec xmlns="http://www.zurich.ibm.com/security/idemix"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xsi:schemaLocation="http://www.zurich.ibm.com/security/idemix ./xsd/ProofSpecification.xsd">

      <Declaration>
        <AttributeId name="id1" proofMode="unrevealed" type="string"/>
        <AttributeId name="id2" proofMode="revealed" type="string"/>
        <AttributeId name="id3" proofMode="revealed" type="string"/>
        <AttributeId name="id4" proofMode="revealed" type="string"/>
        <AttributeId name="id5" proofMode="revealed" type="string"/>
        <AttributeId name="id6" proofMode="revealed" type="string"/>
        <AttributeId name="id7" proofMode="revealed" type="string"/>
        <AttributeId name="id8" proofMode="revealed" type="int"/>
        <AttributeId name="id9" proofMode="revealed" type="string"/>
        <AttributeId name="id10" proofMode="revealed" type="int"/>
      </Declaration>

       <Specification>
          <Credentials>
             <Credential name="someRandomName" credStruct="http://sociotal.inf.um.es/idemix/file/usercredstruct.xml">
                <Attribute name="Id">id1</Attribute>
                <Attribute name="NickName">id2</Attribute>
                <Attribute name="FirstName">id3</Attribute>
                <Attribute name="LastName">id4</Attribute>
                <Attribute name="NationalIdNumber">id5</Attribute>
                <Attribute name="Email">id6</Attribute>
                <Attribute name="Address">id7</Attribute>
                <Attribute name="PostalCode">id8</Attribute>
                <Attribute name="Country">id9</Attribute>
                <Attribute name="PhoneNumber">id10</Attribute>
             </Credential>
          </Credentials>

          <EnumAttributes/>
          <Inequalities/>
           <Commitments>
             <Commitment name="commitment1">
                <Exponent index="0">id3</Exponent>
                <Exponent index="1">id10</Exponent>
             </Commitment>
          </Commitments>
          <Representations/>
          <Pseudonyms/>
          <VerifiableEncryptions/>
          <Messages/>
          </Specification>
    </ProofSpec>

Attributes values of the commitment are included using the API.

#### IdM Verifier API

The Verifier functionality is implemented by the IdemixVerifierHandler class, which is in charge of handling the incomings calls received by the IdemixVerifierServlet. It provides two main methods:

-	BigInteger initiateVerifier()

This method allows initiate the Idemix verification protocol. It returns a nonce from the verifier given a particular set of system parameters.


-	boolean verifyProof(byte[] proof, byte[] proofSpecification, byte[] nonce)

This method allows verifying an Idemix proof of having a credential issued by the Issuer. It requires as input a proof cryptographic message with the CL proof and the proof specification. The proof cryptographic message can contain a set of identity attributes with their values.
Notice that this method cannot been invoked unless the initiate verifier method has been already invoked. This is controlled by the Verifier by means of the HTTP Session. Moreover, the nonce is different for each verification. 


## <a name="capmanager"></a>SocIoTal IdM-Enabled Capability Manager

The IdM-Enabled-Capability-Manager is a web application that allows users to obtain capability tokens using their partial identities. In other words, it allows authenticating and demonstrating their attributes by means of Idemix proofs of having a valid credential issued by the Issuer.

The IdM-Enabled-Capability Manager server implements the Verifier server functionality explained before. In addition after validating the partial identity the IdM-Enabled-Capability Manager allows generation of capability tokens.

The IdM-Enabled-Capability Manager interacts with the Policy Decision Point in order for it to make an authorization decision about generating a token for a given requested resource and action.
The application is accessed by HTTPs. It requires a valid certificate for the client, signed by the CA.

#### Capability Manager API
In order to generate the token, the IdemixCMServlet requires three parameters in the http request.
 
-	action 
-	device
-	resource

Notice that the servlet requires that the client performs the verification protocol before calling the servlet. This is controlled by the application by means of the HTTP session. The subject attributes are taken from the presented partial identity (the Idmeix proof)

The Capability Manager API relies on the  Authorization Manager class which provides a main method for obtaining the capability token: 

- public String getCapabilityToken(PublicKey clientPublicKey, List<String> subject_attributes, String action, String targetResource, String targetDevice) throws AuthorizationException
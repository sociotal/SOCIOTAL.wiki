


# 1.	The Web User Environment	

The Web User Environment (WUE) is the front-end dashboard of the User Environment, designed for desktop and tablets. The Web application integrates various server side components and provides a user-friendly user interface, targeted to end users like citizens. The WUE exposes the following functionalities:	
	
* Tools to create and manage Channels (i.e.,  personal placeholder for a physical device);
* Tools to manage, search and subscribe to data events triggered by Devices deployed in the SocIoTal Context Manager;
* Tools to create and manage connections between two Channels and to set trigger/action-based rules;
* Tools to manage and search SocIoTal Communities of people;
* Tools to manage gathered data and detect anomalies. 

The WUE also includes and orchestrates all the required back-end services in order to provide:	
	
* A set of Web APIs for developers;			
* Message routing from one endpoint to another (e.g., from an API endpoint of a SocIoTal Device to a API endpoint of a third party cloud service);
* Integration with the other involved SocIoTal components (e.g. those concerning security). 

In this tutorial, the WUE will allow us to manage in a simple and comfortable way our connected devices. These devices can be created, connected, subscribed and searched in the SocIoTal system. It is also possible to associate these devices to a particular community of users, in order to protect privacy and control the access to the data they produce. 

## 1.1.	How to use it
The first step for a citizen using the WUE is to create an account which drives to create an associated user profile that can be used to manage our devices. 
A new account can be created pressing the signup button, then the signup form is shown:

![Figure 1 - The signup page](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/1.png)
_**Figure 1 - The signup page**_

**NB:** It is important to insert a valid email because it will be used to confirm your account. Next step is to login with username and password in order to access to the dashboard page. 




# 2.	The Dashboard

The Dashboard is a Web page that provides an overview of the user’s workspace.

![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/2.png)
_**Figure 2 - The SocIoTal Web User Environment Dashboard**_

The Dashboard is our main control panel and it is possible to notice 4 UI components to access to the main 4 entities/concepts to manage our personal IoT environment: 

* **Channels**
* **Devices**
* **Communities**
* **Smartphones**

Each of these components will be explained in the following sections. 



# 3.	Channels
 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/3.png)
_**Figure 3 - The Channels page**_

A Channel is a placeholder, like a personal link, to a SocIoTal physical or virtual Device. It allows to manage a Device and show its details and associate info and produced data. When you click in this box from the dashboard (“View Channels”) it will be shown a list including all your created Channels. 
Currently, it is possible to create 4 different types of Channels:
* **Xively Channel**: a channel connected to a [Xively](https://xively.com) feed
* **SocIoTal Channel**: a channel associated to a SocIoTal device
* **Debug Channel**: an “actuator” channel used to debug received data in a simple log.
* **Community Mail Channel**: an “actuator” Channel, linked to a particular SocIoTal Community, that can be used to send a notification email to all the members of the selected community.
Clicking on a Channel box (“View Details”) it is possible to see the Channel information: like author, channel type, its unique identifier, date, attributes,  etc.. 


![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/4.png)
_**Figure 4 - An example of a Channel Page**_

Channel attributes are shown in a table on the right side of the page. These are the attributes related to the connected Device.
In the Channel page you can also find some details about the data produced by the connected Device (for example, referring to Figure 4, the “NetAtmo@CRS4” Channel is connected to the device “SocIoTal:CRS4:weatherstation:NetAtmo@CRS4”). 
You can gather data from the Device, clicking on the green button with the symbol of “play” . Once you click on it, you will receive an information message about the subscription to the device and the system starts to gather data whenever the data change.
 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/5.png)
_**Figure 5 - An example of a data subscription of a Channel. The data logged is produced by the associated Device.**_
	

Data gathered from this Device is related to all the attributes. In the figure 5 for example, the represented Channel is receiving data for the attributes: “AmbientTemperature, HumidityValue, Atmospheric_Pressure, Atmospheric_CO2”. 

## 3.1.	Creating a Channel
To create a new Channel we need to click in the “+” button on the up-right corner in the channels page. A predefined list of Channels types is shown:
 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/6.png)
_**Figure 6 - Creating a new Channel, Step 1: selecting the Channel type**_

Once you have selected a Channel type, a Channel creation page will appear. Choosing a SocIoTal Channel you will guided to follow some simple steps to connect it to a SocIoTal device. If you choose “Sociotal Channel” the “Step 2 page” will show you a list of available Devices. A Device can then be associated to this channel clicking the “chain” icon  ![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/chain.png)
. 

 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/7.png)

_**Figure 7 - The list of available Devices. Devices are grouped by Communities they belong to. You will be allowed to see only your communities.**_

Once you have select a particular Device, the “New SocIoTal Channel” page it’s shown. You will be asked to enter some information about the new Channel: 

* Name (mandatory)
* Description(optional)
* Tags (optional): comma-separated tags, keywords or information

 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/8.png)
_**Figure 8 - Creating a new Channel form**_

If you click on the “Save” button this Channel will be created and added to your environment and will be shown in the Channel list. Then, it will be possible to receive data from the associated Device, detect anomalies in the data or connect this Channel to another one (for example, to a “Smartphone Channel”).

## 3.2.	The Anomaly Detection Feature
The Anomaly detection feature can be activated from the Channel data table by clicking on the <img src="https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/anomaly.png" width="32"> icon. Anomaly detection allows to receive notifications whenever an anomaly data is received. Anomaly data are highlighted in orange in the data table, as illustrated in figure 9.

 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/9.png)

_**Figure 9 - An anomaly detection example. The anomaly data is highlighted in orange on the data table**_

In Figure 9, an example a weird value of 250 °C has been received from a weather station. Since the user has activated the anomaly detection <img src="https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/anomaly_on.png" width="32">  this data will be displayed as highlighted in orange, in order to catch the user attention. 
Anomaly notification can be suspended by pressing the <img src="https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/anomaly_on.png" width="32">  button. 



## 3.3.	Connecting Channels
A Connection is a link between two Channels. To be more precise, a Sociotal Channel and Xively Channels are source channels (can provide data to another Channel), and a Debug Channel or a Community Mail Channel are destination channels (can only receive data from another Channel). 
A Connection can be configured following a WHEN event occurs DO an action paradigm. For example, it allows a user to set a notification when a particular event occurs,  like sending a notification to a smartphone (if a Smartphone Channel is available. See paragraph ) when a temperature received from a Device is greater than 20 degrees, or when a motion sensor detects a presence in a room. 
To create a Connection you need to press the <img src="https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/plus_blue.png" width="32">  button in the Connection section of the Channel information page. 

 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/10.png)
_**Figure 10 - The WHEN - DO paradigm**_

A popup appears (as shown in the figure 10) and in its top there is a selection with “WHEN” to indicate the “trigger” attribute, in the bottom there is a “DO” section to indicate the destination Channel and the “action” to perform. For example, in Figure 10 is represented a Connection set as: WHEN the AmbientTemperature on the current Channel is greater than 20 degrees, DO log the message “Ambient Temperature is above 20 degrees” on the My_Debug Channel.  

 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/11.png)
_**Figure 11 - A connection created and set following the WHEN - DO paradigm**_




# 4.	Devices
A Device stands for a SocIoTal context element that can provide information data in the SocIotal environment. A Device can be a connected physical device or a virtual service or API. In the WUE, the Devices section is accessible clicking on the “Device” menu on the sidebar on the left. 

 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/12.png)
_**Figure 12 - The devices page**_

Devices are grouped by Communities and each one of them can be associated to a SocIoTal Channel. 


## 4.1.	How to create a new Device and connect it to a Channel 
A new Device can be registered inside the SocIoTal Context Manager using the provided API  or through the WUE  “Devices” page. In that page you can find a <img src="https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/plus_blue.png" width="32">  button on the top right corner. By clicking this button a new page with the list of the available Device types will be shown. 

 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/13.png)
_**Figure 13 - Step 1: selecting the Device type**_

Figure 13 shows the Step 1: here you can select the type of the Device, available types are:
* WeatherStation
* Smartphone (for the F2F interaction)
* Bubble
* Blank
These types are the ones currently available. Other Device types could be added in future. 
If you click on the “WeatherStation” you will be redirected to the “Step 2” page of the wizard. 

 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/14.png)
_**Figure 14 - Step 2: creating the Device**_

Figure 14 shows Step 2,  you need to fill the form providing some Device details:

* Entity Name: the name of the Device
* ID: the id of the device. This identifier is automatically generated from the values inserted in the “project”, “deployment”, “context type” and “entity name”
* Project: the project related to this Device. For example “SocIoTal”.
* Deployment: the deployment where the device is located. For example: “CRS4” or “SAN” (Santander)
* Context Type: The type of the information provided by the Device
* Community: the community where the device belongs to. 
* Attributes: a list of sensors, attributes, properties of the Device. For example a Weather Station can have: “AmbientTemperature”, “Humidity” attributes,  etc...
Attributes can be added pressing the <img src="https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/plus_blue.png" width="32">  button and choosing them from a separate window shown in figure 14. 

 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/15.png)
_**Figure 15 - A list of attributes available for a Weather Station Device.**_

Pressing the save button, the Device is created and saved in the SocIoTal Context Manage. Thus, it will be available in the Devices list and then could be connected to a WUE Channel in order to receive data. See paragraph 3.1.
To receive data you can program your real device to post data using the Context Manager API: https://github.com/sociotal/SOCIOTAL/wiki/SocIoTal-Context-Manager . Take a look to the NGSI10 updateContext API group and this tutorial. 



# 5.	Communities
Devices can be registered in the SocIoTal system without any kind of restriction on their access (public) or can be associated to a community of users in order to be managed and accessed only by the members of that community. To do that you need first to know what is a Community and how you can create it using the Web User Environment. 
A Community is a group of people and Devices with restricted access to resources. A closed environment where people can share information only with the other members of that particular Community.
 
 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/16.png)
_**Figure 16 - A list of Communities in the WUE**_

It is possible to view all the Communities estabilished in the SocIoTal platform by clicking on the “Communities” link, placed in the sidebar of the WUE.
In the main page you can find two sections: 

* My Communities: the Communities where you belong to
* Sociotal Communities: all the Communities available in the SocIoTal environment

By clicking the Community name, you can have access to the Community page as shown in the figure 16. 
 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/17.png)
_**Figure 17 - A Community page: shows the details about the community named “TeamSociotalCRS4”.**_

The Community details include:

* Owner: the owner of the Community
* Description
* Domain: the domain of the Community. “Default” is the only domain available right now.

The members section reports all the members affiliated to the community.
You can manage the community details only if you are the owner. If you are already a member of a Community, you can leave it by pressing the  <img src="https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/leave_community.png" width="32"> button. 
To create a new Community you can press the  <img src="https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/plus_blue.png" width="32"> in the main Community page. The creation of the new one is straightforward: you need to fill the form entering a name and a description. Done.

If you are not a member of a particular Community you can ask owner to join it pressing the <img src="https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/join_community.png" width="32"> button. The owner will receive an email with a confirmation link to accept your request. In case of acceptance you will see the Community listed in the “My communities” section.

 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/18.png)
_**Figure 18 - Details about a Community where you don’t belong to.**_



# 6.	Smartphones
Smartphone is a special type of Channel that can be registered using the SocIoTal [Mobile User Environment](https://github.com/sociotal/mobile-environment). Through this Channel you can receive notifications and alert connecting it to another SocIoTal Channel in the WUE. 
 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/19.png)
_**Figure 19 - The Smartphones page shows all the registered phones for a user**_


The connection example described in 3.3 can be replicated using a Smartphone. For example:
WHEN the AmbientTemperature is greater than 20 degrees, send the “Ambient Temperature is above 20 degrees” push notification to my Samsung Smartphone. 
 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/20.png)
_**Figure 20 - The WHEN DO paradigm applied to a Connection involving a Smartphone Channel**_


 
![](https://github.com/sociotal/SOCIOTAL/blob/master/components/web_user_environment/documentation/images/21.png)
_**Figure 21 - A Connection to a Smartphone for a particular Channel**_


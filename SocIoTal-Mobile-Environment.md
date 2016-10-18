The Android mobile application is the extension of the SocIoTal user environment with the following functionalities:
* adding/ removing device to the user's workspace
* receiving alerts generated using triggers from web environment
* reading last device's values 
 
Adding device to the user's environment workspace can be done by scanning QR code with mobile app. QR code can be generated manually by the user and should contain JSON fields, e.g.:

`{`
    `"sociotal_id": "SocIoTal:Sensor:Fire:Building:Dev_001",`
    `"context": "MyDefualtContext",`
    `"title": "Fire and hear detector",`
    `"unit": "boolean",`
    `"description": "Fire building detector",`
    `"tags": "fire, public",`
    `"channel_type": "SocIoTalChannel"`
`}`

<a href="http://tinypic.com?ref=35ceu5g" target="_blank"><img src="http://i67.tinypic.com/35ceu5g.png" border="0" alt="Image and video hosting by TinyPic"></a>

Requirements:
* Device must be registered first in the Context Manager.
* QR code must contain JSON with all fields from the example above. 

You can generate you own qr code with your content on different websites, e.g.
http://www.qr-code-generator.com/

After scanning QR code the device is added to the user's workspace and is accessible from the list of channels.

<a href="http://tinypic.com?ref=e8juw0" target="_blank"><img src="http://i64.tinypic.com/e8juw0.jpg" border="0" alt="Image and video hosting by TinyPic"></a>

Device (channel) can be deleted, latest values can be obtained on click and user could set triggers on the web environment..

<a href="http://tinypic.com?ref=alqmop" target="_blank"><img src="http://i67.tinypic.com/alqmop.jpg" border="0" alt="Image and video hosting by TinyPic"></a>

When a condition is met, push message with custom text is sent to the user's device

<a href="http://tinypic.com?ref=21onevp" target="_blank"><img src="http://i64.tinypic.com/21onevp.jpg" border="0" alt="Image and video hosting by TinyPic"></a>


The executable .apk for the Android platform could be downloaded from the main repository at https://github.com/sociotal/SOCIOTAL/blob/master/components/mobile_environment/deployment/application/sociotal-mobenv.apk
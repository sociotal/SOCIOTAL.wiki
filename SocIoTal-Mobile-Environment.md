The Android mobile application is the extension of the SocIoTal user environment with the following functionalities:
* adding/ removing device to the user's workspace
* receiving alerts generated using triggers from web environment
* reading last device values 
 
Adding device to the user's environment workspace can be one by scanning QR code with mobile app. QR code can be generated manually by the user and should contain JSON fields, e.g.:

`{`
    `"sociotal_id": "SocIoTal:Sensor:Alcohol:detector:Dev_003",`
    `"context": "MyDefualtContext",`
    `"title": "Alcohol sensor",`
    `"unit": "boolean",`
    `"description": "Public Alcohol detector",`
    `"tags": "alchol, public",`
    `"channel_type": "SocIoTalChannel"`
`}`

Requirements:
* Device must be registered first in the Context Manager. 

You can generate you own qr code with your content on different websites, e.g.
http://www.qr-code-generator.com/

The executable .apk for the Android platform could be downloaded from the main repository at https://github.com/sociotal/SOCIOTAL/blob/master/sociotal-mobenv.apk



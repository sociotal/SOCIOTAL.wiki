The interaction between the Studio and the gateway relies on the HTTP protocol, using REST (REpresentational State Transfer) architectural style. The communication is always initiated by the studio, which can query the gateway to obtain the available devices, services, resources and associated values. The studio can also register a callback, to be notified by the gateway as soon as a resource value evolves.

<h3>Accessing Resources</h3>
<h4>Get the list of service providers</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">GET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">NONE</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">NONE</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">[{"ID": "TV-01"},{"ID": "TV-02"},{"ID": "SmartPlug-0"}]</td>
</tr>
</tbody>
</table>
<h4>Get the description of a given service provider</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">GET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers/{providerID}</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{providerID}: the id of the service provider to be consulted</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">NONE</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers/SmartPlug_0</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{"name":"SmartPlug_0","services":["admin","power_SmartPlug-0"]}</td>
</tr>
</tbody>
</table>
<h4>Get the list of services provided by a given device</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">GET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers/{providerID}/services</td>
</tr>
<tr>
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{providerID}: the id of the service provider to be consulted</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">NONE</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers/SmartPlug_0/services</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">[{"ID": "admin"},{"ID": "power_SmartPlug-0"}]</td>
</tr>
</tbody>
</table>
<h4>Get the description of a given service provided by a specified service provider</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">GET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers/{providerID}/services/{serviceID}</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{providerID}: the id of the provider to be consulted{serviceID}: the id of the service to be consulted</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">NONE</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers/SmartPlug-0/services/power_SmartPlug-0</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{"name":"power_SmartPlug-0","resources":[{"name":"location","type":"PROPERTY"},{"name": "dim","type":"PROPERTY"},{"name": "energy","type":"SENSOR"},{"name": "power", "type":"ACTION"},{"name": "status","type":"STATEVARIABLE"}]</td>
</tr>
</tbody>
</table>
<h4>Get the list of the resources exposed by a given service provided by a specified service provider</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">GET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers/{providerID}/services/{serviceID}/resources</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{providerID}: the id of the service provider to be consulted{serviceID}: the id of the service to be consulted</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">NONE</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers/SmartPlug-0/services/power_SmartPlug-0/resources</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">[{"ID": "dim"},{"ID": "energy"},{"ID": "power"},{"ID": "status"}]</td>
</tr>
</tbody>
</table>
<h4>Get the description of a given resource exposed by a specified service of a specified service provider</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">GET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers/{providerID}/services/{serviceID}/resources/{resourceName}</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{providerID}: the id of the service provider to be consulted{serviceID}: the id of the service to be consulted{resourceName}: the name of the resource to be consulted</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">NONE</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers/SmartPlug-0/services/power_SmartPlug-0/resources/status</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{"accessMethods":[{"name":"GET","parameters":[]},{"name":"GET","parameters":[{"name":"attributeName","constraints":[],"type":"string","fixed":false}]},{"name":"SET","parameters":[{"name":"attributeName","constraints":[],"type":"string","fixed":false},{"name":"value","constraints":[],"type":"java.lang.Object","fixed":false}]},{"name":"SET","parameters":[{"name":"value","constraints":[],"type":"java.lang.Object","fixed":false}]},{"name":"SUBSCRIBE","parameters":[{"name":"attributeName","constraints":[],"type":"string","fixed":false},{"name":"listener","constraints":[],"type":"fr.cea.sna.gateway.core.model.message.Recipient","fixed":false},{"name":"conditions","constraints":[],"type":"java.util.Set","fixed":false}]},{"name":"SUBSCRIBE","parameters":[{"name":"listener","constraints":[],"type":"fr.cea.sna.gateway.core.model.message.Recipient","fixed":false},{"name":"conditions","constraints":[],"type":"java.util.Set","fixed":false}]},{"name":"SUBSCRIBE","parameters":[{"name":"listener","constraints":[],"type":"fr.cea.sna.gateway.core.model.message.Recipient","fixed":false}]},{"name":"SUBSCRIBE","parameters":[{"name":"attributeName","constraints":[],"type":"string","fixed":false},{"name":"listener","constraints":[],"type":"fr.cea.sna.gateway.core.model.message.Recipient","fixed":false}]},{"name":"SUBSCRIBE","parameters":[{"name":"subscriptionId","constraints":[],"type":"string","fixed":false}]},{"name":"UNSUBSCRIBE","parameters":[{"name":"attributeName","constraints":[],"type":"string","fixed":false},{"name":"subscriptionId","constraints":[],"type":"string","fixed":false}]}],"name":"status","attributes":[{"name":"value","type":"boolean","metadata":[{"name":"modifiable","value":"UPDATABLE","type":"fr.cea.sna.gateway.core.Modifiable"},{"name":"friendlyName","value":"status","type":"string"}]}],"type":"SENSOR"}</td>
</tr>
</tbody>
</table>
<h4>Get the data of a given data resource (PropertyResource, StateVariableResource, SensorDataResource) exposed by a specified service of a specified service provider</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">GET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers/{providerID}/services/{serviceID}/resources/{resourceName}/GET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{providerID}: the id of the service provider to be consulted{serviceID}: the id of the service to be consulted{resourceName}: the name of the resource to be get</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">NONE</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers/SmartPlug-0/services/power_SmartPlug-0/resources/status/GET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{"response":{"timestamp":1463986920000,"name":"status","value":true,"type":"boolean"},"statusCode":200,"uri":"/SmartPlug-0/power_SmartPlug-0/status"}</td>
</tr>
</tbody>
</table>
<h4>Modify the data of a given data resource (ModifiablePropertyResource, StateVariableResource, SensorDataResource) exposed by a specified service of a specified service provider</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">POST</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers/{providerID}/services/{serviceID}/resources/{resourceName}/SET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{prvoiderID}: the id of the service provider to be consulted{serviceID}: the id of the service to be consulted{resourceName}: the name of the resource to be set</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">JSON data associated to the resource specifying the new data value and metadata</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers/SmartPlug-0/services/power_SmartPlug-0/resources/status/SET</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{"value":0}</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{"name": "status","type": "class java.lang.Integer","value": 0}</td>
</tr>
</tbody>
</table>
<h4>Invoke the given action resource exposed by a specified service of a specified service provider</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">POST</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers/{providerID}/services/{serviceID}/resources/{resourceName}/ACT</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{providerID}: the id of the service provider to be consulted{serviceID}: the id of the service to be consulted{resourceName}: the name of the resource to be invoked</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">JSON data specifying the input parameters</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers/TV-01/services/PlayerService_TV-01/resources/play/ACT</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{ "parameters": [ {"name":"current-media-id","type":"java.lang.String","value":"movie.mov"} ] }</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{ "message": "Playing the given media movie.mov","modified resources": ["current-media","state" ],"status": "SUCCESS" }</td>
</tr>
</tbody>
</table>
<h4>Subscribe to a resource exposed by a specified service of a specified service provider</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">POST</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers/{providerID}/services/{serviceID}/resources/{resourceName}/SUBSCRIBE</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{providerID}: the id of the service provider to be consulted{serviceID}: the id of the service to be consulted{resourceName}: the name of the resource to be invoked</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">JSON data specifying the input parameters</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers/TV-01/services/PlayerService_TV-01/resources/play/ACT</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{ "callback": "http://host:port/callback"}</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{ "<span class="attribute">response</span>": <span class="value">{ "<span class="attribute">subscriptionId</span>": <span class="string">"string"</span> }</span>, "<span class="attribute">statusCode</span>": <span class="value"><span class="number">0</span></span>, "<span class="attribute">uri</span>": <span class="value"><span class="string">"string"</span> }</span></td>
</tr>
</tbody>
</table>
<h4>Unsubscribe to a resource exposed by a specified service of a specified service provider</h4>
<table style="border-style: solid; border-width: 1px;" width="643">
<tbody>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">HTTP METHOD</td>
<td style="border-style: solid; border-width: 1px;" width="472">POST</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Signature:</td>
<td style="border-style: solid; border-width: 1px;" width="472">/providers/{providerID}/services/{serviceID}/resources/{resourceName}/UNSUBSCRIBE</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Path Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{providerID}: the id of the service provider to be consulted{serviceID}: the id of the service to be consulted{resourceName}: the name of the resource to be invoked</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters:</td>
<td style="border-style: solid; border-width: 1px;" width="472">JSON data specifying the input parameters</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Request Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{http://host:port}/sensinact/providers/TV-01/services/PlayerService_TV-01/resources/play/ACT</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Data Parameters Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{ "usid": "callbackId"}</td>
</tr>
<tr style="border-style: solid; border-width: 1px;">
<td style="border-style: solid; border-width: 1px;" width="170">Response Example:</td>
<td style="border-style: solid; border-width: 1px;" width="472">{ "<span class="attribute">statusCode</span>": <span class="value"><span class="number">0</span></span>, "<span class="attribute">uri</span>": <span class="value"><span class="string">"string"</span> }</span></td>
</tr>
</tbody>
</table>
<h2>Example of sNa applications</h2>
<h3>Switching ON/OFF a light</h3>
<pre class="code highlight js-syntax-highlight plaintext solarized-light"><code>resource ON=[local/PhilipsHue-2/power/turn_on]
resource OFF=[local/PhilipsHue-2/power/turn_off]
resource button=[local/0xfeff3651/a/contact]

on button.subscribe()

if button.get() == true do
  ON.act()
else do 
  OFF.act()
end if
</code></pre>
<h3>Notify KODI on contact</h3>
<pre class="code highlight js-syntax-highlight plaintext solarized-light"><code>resource NOTIF=[local/Kodi_OpenELEC/gui/gui.shownotification]
resource contact=[local/0x008b46e8/window/contact]

on contact.subscribe()

if contact.get() == true do
  NOTIF.act("Title", "Message", "info", 10000)
end if</code></pre>
<h3>Change color using remote controller</h3>
<pre class="code highlight js-syntax-highlight plaintext solarized-light"><code>resource GREEN=[local/PhilipsHue-2/color/turn_green]
resource RED=[local/PhilipsHue-2/color/turn_red]
resource BLUE=[local/PhilipsHue-2/color/turn_blue]
resource OFF=[local/PhilipsHue-2/color/turn_off]
resource controller=[local/Kodi_OpenELEC/remote-control/buttonpressed]

on controller.subscribe()

if controller.get() == 59 do
  GREEN.act()
else if controller.get() == 142 do
  RED.act()
else if controller.get() == 143 do
  BLUE.act()
else do
  OFF.act()
end if</code></pre>

     
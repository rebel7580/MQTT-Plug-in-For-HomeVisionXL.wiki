<!-- $Revision: 1.2 $ -->
<!-- $Date: 2021/03/15 23:58:55 $ -->
<!-- -->
<html><head><title>
MQTT - Tips for Interfacing HomeVision with Home Assistant
</title>
<link rel="prev" href="index">
<link rel="next" href="HomeVision Discovery How-to">
</head>
<body>
<font size=12 color=#0000FF><b>Tips for Interfacing HomeVision with Home Assistant</b></font>

<!-- <h1>**This is a draft work-in-progress and may have significant errors and/or discuss features not yet made public!**</h1>
-->
<h1>Overview</h1>
This help discusses ways to connect Home Assistant to your HomeVision controller running HomeVisionXL.
Emphasis is on using MQTT as the connecting method and assumes you have an MQTT broker running in your system.
<h2>Basics of the HomeVisionXL MQTT plug-in</h2>
First let's go over the basics. The MQTT plug-in provides support for monitoring and controlling of both HomeVision "internal" objects like x10, lights, vars, flags, etc. via MQTT, and "External" devices such as ESP8266 based products running 
<a href="https://tasmota.github.io/docs/">Tasmota</a>
software.
This Help doesn't go into all the details of the MQTT plug-in. See
<!--
[[MQTT Help|Help]]
-->
<a href="index.html">MQTT Help</a>
for that.
<h3>How the MQTT plug-in Handles Internal Objects</h3>
The MQTT plug-in exposes internal objects to the MQTT system by <i>publishing</i> STATE topics to report an object's state and by <i>subscribing</i> to COMMAND topics that can control the internal object. Only internal objects included in the MQTT plug-in's "Int Objects" configuration screen are exposed.

When an exposed internal object changes state, it typically produces one or two MQTT messages, depending on options chosen in "Settings":

<pre>
    stat/topic/POWER ON
</pre> 

and/or

<pre>
    stat/topic/RESULT {"POWER":"ON","Dimming":"100}
</pre>

An internal object can be controlled by sending an MQTT message like this:

<pre>
    cmnd/topic/POWER ON 50
</pre>

<h3>How the MQTT plug-in Handles External Devices</h3>
The MQTT plug-in can track the state of and control external devices by <i>subscribing</i> to STATE topics and <i>publishing</i> command messages. Only external devices included in the MQTT plug-in's "Ext Devices" configuration screen are monitored.

When an external device changes state, it typically produces one or two MQTT messages, depending on device settings:

<pre>
    stat/topic/POWER ON
</pre> 

or

<pre>
    stat/topic/RESULT {"POWER":"ON","Dimming":"100}
</pre>

The MQTT plug-in can respond to these STATE messages in a number of ways, such as changing flags or variables, running macros, executing procedures, or any combination of these. 
<br>
<br>
An external device can be controlled by sending an MQTT message like this:

<pre>
    cmnd/topic/POWER ON 50
</pre>

It's important to keep in mind that the above are examples, and there is significant variation in how all this is done, which can be taken advantage of when interfacing with Home Assistant. For Home Assistant, this means that **virtual** external devices can be created and used to cause actions in HomeVision.
<h2>MQTT Auto Discovery</h2>
You can find out more about how to run Discovery here:
<!--
[[How to Use the MQTT Plug-in's Home Assistant Auto Discovery.|How-to-Use-the-MQTT-Plug-in's-Home-Assistant-Auto-Discovery]]
-->
<a href="HomeVision Discovery How-to.html">How to Use the MQTT Plug-in's Home Assistant Auto Discovery.</a><br>
<br>
<br>
For systems where you want to expose a significant number of internal objects to Home Assistant, the MQTT plug-in provides an Auto Discovery feature that pushes discovery messages to Home Assistant, negating the need to enter each object's code into your <i>configuration.yaml</i>.
Valid object types are x10, light, var, flag, flag_b input, output, analog, temp, ir, hvac and caseta.
Due to the complexities of proper handling of variables, they are included in discovery as sensors (read-only). More complex variable handling must be done manually. See <a href="#Variables">Variable Options</a> in the <a href="#Other">Other Tips</a> section for more information.
<br>
<br>
An MQTT discovery message is sent in the form:
<pre>
    homeassistant/{entity type}/{id}/config {payload}
</pre>
{entity type} is a Home Assistant defined entity.
<br>
{id} is a unique id constructed from the MQTT plug-in's client ID and the object's ID. This assures a unique ID even if for some (probably very unlikely) reason another HomeVisionXL MQTT is running in your system.
<br>
{payload} is the required Home Assistant definition of elements for the entity.
<br>
<br>
For each object type, MQTT Discovery creates a separate "device" that groups all entities created for that type.
 Device names will be "HomeVision {Object_type}"
<br>
<br>
The following entity types are created according to the Object type:
<br>
<br>
<div align="center">
<table border="3" cellspacing="0">
 <tr>
  <th>HomeVision Object</th>
  <th>Entity Type</th>
  <th>Device Name</th>
 </tr>
 <tr>
  <td align="center">X-10, Light, Caseta:
  Dimming capable</td>
  <td align="center">light</td>
  <td>HomeVisionXL X10
  <br>HomeVisionXL Light
  <br>HomeVisionXL Caseta</td>
 </tr>
 <tr>
  <td align="center">X-10, Caseta:
  Appliance or switch module</td>
  <td align="center">switch</td>
  <td>HomeVisionXL X10
  <br>HomeVisionXL Caseta</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">switch</td>
  <td>HomeVisionXL Flag</td>
 </tr>
 <tr>
  <td align="center">Flag_b</td>
  <td align="center">binary_sensor</td>
  <td>HomeVisionXL Flag_b</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">sensor</td>
  <td>HomeVisionXL Var</td>
 </tr>
 <tr>
  <td align="center">IR</td>
  <td align="center">switch</td>
  <td>HomeVisionXL Ir</td>
 </tr>
 <tr>
  <td align="center">Input</td>
  <td align="center">binary_sensor</td>
  <td>HomeVisionXL Input</td>
 </tr>
 <tr>
  <td align="center">Output</td>
  <td align="center">switch</td>
  <td>HomeVisionXL Output</td>
 </tr>
 <tr>
  <td align="center">Analog Input</td>
  <td align="center">sensor</td>
  <td>HomeVisionXL Analog</td>
 </tr>
  <tr>
  <td align="center">DTS (temp)</td>
  <td align="center">sensor</td>
  <td>HomeVisionXL Temp</td>
 </tr>
  <tr>
  <td align="center">HVAC</td>
  <td align="center">climate</td>
  <td>HomeVisionXL Hvac</td>
 </tr>
 </table>
 </div>
<br>
<br>
Auto Discovery assumes that in MQTT Configuration "Settings", the "State Response" settings are all checked, and "Response uses OFF/ON" are all checked.
<i>Changing these settings will likely result in Discovered entities not working as expected.</i>
<br>
<br>
Auto Discovery does use the "Command Prefix", "State Prefix" and "Power Postfix" settings, and works with Object topics in any of the six standard topic templates: &lt;T&gt;, &gt;T&lt;, &lt;&gt;T, T&lt;&gt;, &gt;&lt;T, T&gt;&lt;. [revision 1.100 or later.]
<br>
<br>
The JSON formatted payload is expanded for readability.
<br>
<br>
Note: Actual discovery payloads may use abbreviated configuration variables.
<br>
<br>
<h3>X-10, Light Objects, Caseta</h3>
Defined as "light" entities.
For Caseta, the Caseta plug-in must be enabled. 
<pre>
homeassistant/light/HVXLb1d0d912ed315aad_C-9/config
{
        "unique_id": "HVXLb1d0d912ed315aad_C-9",
        "name": "C-9 Kitchen_Sink",
        "state_topic": "stat/KitchenSink/RESULT",
        "command_topic": "cmnd/KitchenSink/POWER",
        "payload_on": "ON",
        "payload_off": "OFF",
        "state_value_template": "{{ value_json.POWER }}",
        "brightness_command_topic": "cmnd/KitchenSink/POWER",
        "brightness_state_topic": "stat/KitchenSink/RESULT",
        "brightness_scale": 100,
        "brightness_value_template": "{{ value_json.Dimmer }}",
        "on_command_type": "brightness",
        "qos": 1,
        "retain": false,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_X10"
                ],
                "name": "HomeVision X10",
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
        }
}
</pre>
If a device is defined as a appliance or switch module, it will be set up as a switch entity instead.
<pre>
homeassistant/switch/HVXLb1d0d912ed315aad_C-11/config
{
        "unique_id": "HVXLb1d0d912ed315aad_C-11",
        "name": "C-9 Kitchen_Sink",
        "state_topic": "stat/Coffee/RESULT",
        "command_topic": "cmnd/Coffee/POWER",
        "payload_on": "ON",
        "payload_off": "OFF",
        "value_template": "{{ value_json.POWER }}",
        "qos": 1,
        "retain": false,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_X10"
                ],
                "name": "HomeVision X10",
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
        }
}
</pre>
<h3>Flags</h3>
Defined as "switch" entities. In this case, the STATE RESULT payload uses "STATE" instead if "POWER". 
<pre>
homeassistant/switch/HVXLb1d0d912ed315aad_FL-18/config
{
        "unique_id": "HVXLb1d0d912ed315aad_FL-18",
        "name": "FL-18 Trace_1",
        "state_topic": "stat/Trace1/RESULT",
        "value_template": "{{ value_json.STATE }}",
        "command_topic": "cmnd/Trace1/POWER",
        "payload_on": "Set",
        "payload_off": "Clear",
        "state_on": "Set",
        "state_off": "Clear",
        "qos": 1,
        "retain": false,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_Flag"
                ],
                "name": "HomeVision Flag",
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
        }
}
</pre>
Alternatively, a flag can be defined as a binary_sensor (use "flag_b" as the object type). The flag would be read-only from the perspective of Home Assistant.
"device_class" is set if found in the input's "Description" field. Must be a valid sensor device class. See Note.
<pre>
homeassistant/binary_sensor/HVXLb1d0d912ed315aad_FL-26b/config
{
        "unique_id": "HVXLb1d0d912ed315aad_FL-26b",
        "name": "FL-26b Gar_Dr_Report_OnTime",
        "state_topic": "stat/GarDrReportOnTime/RESULT",
        "value_template": "{{ value_json.STATE }}",
        "payload_on": "Set",
        "payload_off": "Clear"
        "device_class: "garage_door",
        "qos": 1,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_Flag_b"
                ],
                "name": "HomeVision Flag_b",
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
        }
}
</pre>
<h3>Variables</h3>
Defined as "sensor" entities. 
"device_class" is set if found in the input's "Description" field. Must be a valid sensor device class. See Note.
See <a href="#Variables">Variable Options</a> in the <a href="#Other">Other Tips</a> section for other uses of variables.
<pre>
homeassistant/sensor/HVXLb1d0d912ed315aad_VA-145/config
{
        "unique_id": "HVXLb1d0d912ed315aad_VA-145",
        "name": "VA-145 Battery Level",
        "state_topic": "stat/BatteryLevel/RESULT",
        "value_template": "{{ value_json.STATE }}",
        "device_class": "battery",
        "qos": 1,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_Var"
                ],
                "name": "HomeVision Var,
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
        }
 }
</pre>
<h3>Inputs</h3>
Defined as "binary Sensor" entities. "payload_on" and "payload_off" are defined as the text in HomeVisionXL's <i>Input Port Summary's</i> "Low State Label" and "High State Label", respectively.  "device_class" is set if found in the input's "Description" field. Must be a valid binary_sensor device class. See Note.
Binary sensors do not have a "retain" option.
<pre>
homeassistant/binary_sensor/HVXLb1d0d912ed315aad_IB-5/config
{
        "unique_id": "HVXLb1d0d912ed315aad_IB-5",
        "name": "IB-5 Door1",
        "state_topic": "stat/Door1/RESULT",
        "value_template": "{{ value_json.STATE }}",
        "payload_on": "Open",
        "payload_off": "Closed",
        "device_class": "garage_door",
        "qos": 1,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_Input"
                ],
                "name": "HomeVision Input",
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
        }
}
</pre>
<h3>Outputs</h3>
Defined as "switch" entities. "state_on" and "state_off" are defined as the text in HomeVisionXL's <i>Output Port Summary's</i>"High State Label" and "Low State Label", respectively. Note: this is opposite of inputs!
<pre>
homeassistant/switch/HVXLb1d0d912ed315aad_OA-3/config
{
        "unique_id": "HVXLb1d0d912ed315aad_OA-3",
        "name": "OA-3 Sprinkler_Enable",
        "state_topic": "stat/SprinklerEnable/RESULT",
        "value_template": "{{ value_json.STATE }}",
        "command_topic": "cmnd/SprinklerEnable/POWER",
        "payload_on": "high",
        "payload_off": "low",
        "state_on": "Enabled",
        "state_off": "Disabled",
        "qos": 1,
        "retain": false,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_Output"
                ],
                "name": "HomeVision Output",
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
        }
}
</pre>
<h3>IR</h3>
Defined as "switch" entities. Number of repeats is set to 1. 
Because IR objects have no real "on/off" state, IR switches will show as Off, and when clicked to On, will shortly return back to the Off position, since the state message payload will not match.
<pre>
homeassistant/switch/HVXLb1d0d912ed315aad_IR-152/config
{
        "unique_id": "HVXLb1d0d912ed315aad_IR-152",
        "name": "IR-152 Candles_on",
        "state_topic": "stat/Candleson/RESULT",
        "value_template": "{{ value_json.STATE }}",
        "command_topic": "cmnd/Candleson/POWER",
        "payload_on": "ON 1",
        "payload_off": "Off 1",
        "state_on": "ON",
        "state_off": "Unknown",
        "qos": 1,
        "retain": false,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_Ir"
                ],
                "name": "HomeVision Ir",
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
        }
}
</pre>
IR entities can also be used in Buttons, which makes a little more sense UI-wise. These can be added manually in the UI, which will create a button object like this:
<pre>
      - type: button
        tap_action:
          action: toggle
        entity: switch.ir_119_comcast_nav_up
        show_name: false
        name: UP
        show_icon: true
        icon: 'mdi:arrow-up-box'
        icon_height: 50px
        hold_action:
          action: none
</pre>
<h3>Digital Temperature Sensors</h3>
Defined as "sensor" entities.  "device_class" is set if found in the input's "Description" field. Must be a valid sensor device class. See Note. If the "device_class" word is followed by a "-F" or "-C", "unit_of_measurement" is set to "F" or "C" accordingly. Otherwise it is set to "F".
If no device class is found in the Description, then "device_class" is set to "temperature" and "unit_of_measurement" is set to F.
Sensors do not have a "retain" option.
<pre>
homeassistant/sensor/HVXLb1d0d912ed315aad_TE-0/config
{
        "unique_id": "HVXLb1d0d912ed315aad_TE-0",
        "name": "TE-0 Digital_temp_sensor_0",
        "state_topic": "stat/Digitaltempsensor0/RESULT",
        "value_template": "{{ value_json.STATE }}",
        "unit_of_measurement": "F",
        "device_class": "temperature",
        "qos": 1,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_Temp"
                ],
                "name": "HomeVision Temp",
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
        }
}
</pre>
<h3>Analog Inputs</h3>
Defined as "sensor" entities. 
"device_class" is set if found in the input's "Description" field. Must be a valid sensor device class. See Note.
<pre>
homeassistant/sensor/HVXLb1d0d912ed315aad_AN-0/config
{
        "unique_id": "HVXLb1d0d912ed315aad_AN-0",
        "name": "AN-0 Analog_Input_0",
        "state_topic": "stat/AnalogInput0/RESULT",
        "value_template": "{{ value_json.STATE }}",
        "device_class": "battery",
        "qos": 1,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_Analog"
                ],
                "name": "HomeVision Analog",
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
        }
 }
</pre>
<h3>HVAC</h3>
Defined as "climate" entities. This is for HVAC native support for RCS TX-15 type thermostats. Assumes F.
While the HVAC returns modes in Title case, the climate entity requires them in lower case. The mode_, hold_, and fan_ state_templates convert them to lower case. When Home Assistant sends commands to the HVAC, it sends in lower case, but the MQTT plug-in is case-insensitive on receive.
<br>
<br>
When HVAC status is sent from HomeVisionXL, "Fan" reports either "Auto" or "On". The "Auto" here conflicts with the mode ("HVAC") of "Auto". Since the fan keywords used to set the fan mode are "fanauto" and "fanon", these are defined as the <i>Fan_modes</i> items, and the <i>fan_mode_state_template</i> prepends "fan" to what it receives (either "Auto" or "On").
<pre>
homeassistant/climate/HVXLb1d0d912ed315aad_HV-1/config
{
        "unique_id": "HVXLb1d0d912ed315aad_HV-1",
        "name": "HV-1 Zone1",
        "modes": [
                "auto",
                "off",
                "cool",
                "heat"
        ],
        "fan_modes": [
                "fanauto",
                "fanon"
        ],
        "hold_modes": [
                "run",
                "hold"
        ],
        "mode_command_topic": "cmnd/Zone1/POWER",
        "hold_command_topic": "cmnd/Zone1/POWER",
        "temperature_command_topic": "cmnd/Zone1/POWER",
        "fan_mode_command_topic": "cmnd/Zone1/POWER",
        "current_temperature_topic": "stat/Zone1/RESULT",
        "current_temperature_template": "{{ value_json.Temperature }}",
        "mode_state_topic": "stat/Zone1/RESULT",
        "mode_state_template": "{{ value_json.HVAC|lower }}",
        "hold_state_topic": "stat/Zone1/RESULT",
        "hold_state_template": "{{ value_json.Control|lower }}",
        "temperature_state_topic": "stat/Zone1/RESULT",
        "temperature_state_template": "{{ value_json.Setpoint }}",
        "fan_mode_state_topic": "stat/Zone1/RESULT",
        "fan_mode_state_template": "{{ \\\"fan\\\" + value_json.Fan|lower }}",
        "temperature_unit": "F",
        "precision": 1.0,
        "max_temp": 99,
        "min_temp": 55,
        "qos": 1,
        "retain": false,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_Hvac"
                ],
                "name": "HomeVision Hvac",
                "model": "TX-15",
                "manufacturer": "RCS",
        }
}
</pre>
Note: For sensors and binary sensors, "device_class" can be set by placing the following in the Object's Description field in HomeVisionXL.
(Other text is allowed in the Description as well.)
<pre>
   dc:<i>device_class</i>
</pre>
where <i>device_class</i> is a valid device class name for the sensor or binary sensor. No checking is done to make sure the string is a valid device class. 
<h2 id="Other">Other Tips</h2>
<h3 id="Variables">Variable Options</h3>
Straightforward, direct control of variables from the Home Assistant UI is not supported via MQTT Discovery.
For applications other than sensors, it is possible to include HomeVision variables as part of automations, so application-specific configurations could be done.
<br>
<br>
For a simple application of a variable, 
create a slider that takes its value from a State message from HomeVisionXL and transmits back a new value if the slider is manually changed.
This can be done by creating an "input number" entity (to create the slider) along with two automations. 
<br>
<br>
The easiest way to create the input_number entity in Home Assistant is Configuration->Helpers->Add Helper->Number.
<br>
<br>
There are blueprints for the two automations. You can get them into Home Assistant by Configuration->Blueprints->Import Blueprints and use the following URIs:
<br>
<br>
<a href="http://github.com/rebel7580/Home-Assistant/blob/master/get_variable.yaml">https://github.com/rebel7580/Home-Assistant/blob/master/get_variable.yaml</a>
<br>
<a href="http://github.com/rebel7580/Home-Assistant/blob/master/set_variable.yaml">https://github.com/rebel7580/Home-Assistant/blob/master/set_variable.yaml</a>
<br>
<br>
For each variable you want to expose in Home Assistant:
<ul>
<li>First create the input_number entity for the variable you want to set/read.
<li>Create an automation from the "Get Variable" blueprint to read the value of the HomeVision variable.
<li>Create an automation from the "Set Variable" blueprint to set the value of the HomeVision variable.
</ul>
You do not need to create both automations if you only want to either just read or just set the variable.
<br>
<br>
If you wish to enter directly in YAML, here is an example.
You will need to replicate these three sets of code for each variable you want to support, making sure you change the Var names and topics.
<pre>
# Example configuration.yaml entry using 'input_number' in an action in an automation
input_number:
  var_145:
    name: Var 145 Slider
    min: 1
    max: 255
    step: 1
    unit_of_measurement: step
</pre>    
The automations should be in <i>automation.yaml</i> or after the <code>automation: !include automations.yaml</code> line in <i>configuration.yaml</i>.
<pre>
# This automation script runs when a value is received via MQTT
# It sets the value slider on the GUI. Note: the next line may be different if this automation is contained in <i>automation.yaml</i> instead of <i>configuration.yaml</i>.
automation myvars:
  - alias: Set var 145
    trigger:
      platform: mqtt
      topic: 'stat/Var145/RESULT'
    action:
      service: input_number.set_value
      data:
        entity_id: input_number.var_145
        value: "{{ trigger.payload_json.STATE }}"
</pre>
<pre>
# This second automation script runs when the slider is moved.
# It publishes its value to the same MQTT topic as myvars.
  - alias: slider moved
    trigger:
      platform: state
      entity_id: input_number.var_145
    action:
      service: mqtt.publish
      data:
        topic: 'cmnd/Var145/POWER'
        payload: "{{ states('input_number.var_145') | int }}"

</pre>
<h3>Running Macros, Setting Flags and Variables and Executing Other Actions.</h3>
The handling of external devices has significant capabilities for executing actions within HomeVisionXL. When a MQTT State messages is received by the MQTT plug-in, an number of actions can be done.
We can use these capabilities to enable Home Assistant to do these actions. The way to do this is to create a "virtual" external device., i.e., one defined in the "Ext Devices" MQTT configuration screen, but does not actually physically exist. Instead, we will program Home Assistant to be that "device".
<br>
<br>
<b><i>Example to run different macros when "on" and when "off". Useful for a Home Assistant UI switch.</i></b>
<br>
<br>
First, in MQTT Configuration Ext Devices, set up an virtual external device with an appropriate descriptive topic and the ON and Off macros you want to run defined in the On and Off macro fields.
<br>
<br>
<p align="center">
  <img alt="HA_Outside_Deco_Config" src="https://github.com/rebel7580/img/blob/master/HA_Outside_Deco_Config.png?raw=true"/>
<br>
  <img alt="HA_Outside_Deco_Config" src="HA_Outside_Deco_Config.png">
</p>
<br>
<br>
Next set up a switch in Home Assistant's <i>configuration.yaml</i> (Since this is an external device, you can't use MQTT discovery):
<pre>
- switch:
  - platform: mqtt
    unique_id: "HA_Outside_Deco"
    name: "HA_Outside_Deco"
    state_topic: "stat/HA_Outside_Deco/POWER"
    command_topic: "stat/HA_Outside_Deco/POWER"
    payload_on: "ON 1"
    payload_off: "OFF"
    state_on: "ON 1"
    state_off: "OFF"
    qos: 1
</pre>
Note that <i>command_topic</i>and the <i>state_topic</i> are the same. Since HomeVisionXL responds to state messages to execute actions, Home Assistant must send a "stat" message to the MQTT plug-in. Home Assistant also will listen to the <i>state_topic</i>, so will hear its own message an assure that the switch is in the correct state.

Lastly, add in a switch to your UI.

Using the same basic switch design as above, here are two other ways to do things in HomeVisionXL.
<br>
<br>
<b><i>Using triggers for different on/off complex actions:</i></b>
<br>
<br>
This one shows how to use standard ON/OFF triggers to execute actions more complex than just one macro each for ON and OFF. It uses a serial command to the <i>action plug-in</i> to run the macros, then a serial command to <i>custom plug-in</i> to control a candles object.
<br>
<br>
<p align="center">
  <img alt="HA_Indoor_Deco_Config" src="https://github.com/rebel7580/img/blob/master/HA_Indoor_Deco_Config.png?raw=true"/>
<br>
  <img alt="HA_Indoor_Deco_Config" src="HA_Indoor_Deco_Config.png">
</p>
<br>
<br>
<b><i>Using a single trigger for complex actions:</i></b>
<br>
<br>
This one shows using a single trigger (independent of ON/OFF) to send a series of IR commands. 
<br>
<br>
<p align="center">
  <img alt="HA_NBC_Config" src="https://github.com/rebel7580/img/blob/master/HA_NBC_Config.png?raw=true"/>
<br>
  <img alt="HA_NBC_Config" src="HA_NBC_Config.png">
</p>
<br>
<br>
The compete trigger command (obscured in the screen shot) is:
<pre>
    action: ir transmit 28 1,ir transmit 114 1,wait for 500,
            ir transmit 116 1,wait for 500,ir transmit 110 1;
</pre>
In this example, IR is used, but with a virtual external device to allow for more complex command execution. Consequently, a switch should be added manually to your <i>configuration.yaml</i>. Here is what the switch code would look like:

<pre>
switch:
  - platform: mqtt
    unique_id: IR_HA_NBC
    name: "IR_HA_NBC"
    state_topic: "stat/HA_NBC/POWER"
    command_topic: "stat/HA_NBC/POWER"
    payload_on: "ON 1"
    payload_off: "Off 1"
    state_on: "ON"
    state_off: "Unknown"
    qos: 1
</pre>

<h3>Running Scheduled and Periodic Events</h3>
You can execute a Scheduled Event or Periodic Event by using the trigger option in a virtual external device.
It may be useful to run these after being triggered by some Home Assistant event, in addition to what HomeVision's schedule is doing.
They also can be used simply as additional macro space, <i>especially if put in the "Disabled" state</i>, where they normally won't run via a schedule or period.
<br>
<br>
To do this, in a virtual external device's "Configure Device" screen, select "Trigger" and set the "Trigger:" field to something like this:

<pre>
    action: se run 3;
</pre>

which will run Scheduled Event #3.
<h3>Running Other Objects</h3>
The previous Tip was called out specifically because it can be used to add in macro capability for those who have run out of macro space.
However the idea can be extended to virtually all items in HomeVisonXL. Since the trigger simply sends whatever is there to HomeVisionXL's serial command processor, you can set triggers for anything the Action plug-in can do (or any other plug-in with its own defined serial commands), and, along with the trigger's capability to make run-time substitutions in a trigger string, Home Assistant may be able to trigger different things based on the payload sent.
In an extreme case, the trigger could be just "%M", in which case Home Assistant would put in the payload the complete trigger string to execute. See
<!--
[[Triggers|Help#triggers]] in [[MQTT Help|Help]]
-->
Triggers in <a href="index.html">MQTT Help</a>
for more details.
<h3>Refreshing HomeVision Objects</h3>
There may be instances (like restarting Home Assistant) where the current status of HomeVision objects is not reflected by Home Assistant. The MQTT plug-in provides a special topic to force all listed objects to report their status: 
<pre>
        Full Topic                        Payload
    cmnd/homevision/<i>object_type</i>/POWER    empty or "?"
or
    cmnd/homevision/POWER                empty or "?"
</pre>
If you have this issue, you may want to consider adding a button to send this message, or create an automation to issue the command at an appropriate time.
### Retain Option for Objects
You may also want to consider, as a possible alternative to the previous, whether to enable "retain" for objects that are tracked by Home Assistant.
This should allow Home Assistant to automatically pick up status via the MQTT broker's retained messages feature.
"Retain" is an option in the MQTT plug-in's <i>Configure Object</i> screen.
<br>
<br>
<b>DO NOT confuse</b> the above "retain" with the retain attribute in the Home Assistant discovery payload.
The retain in the Home Assistant discovery payload governs the retain setting of messages sent OUT by HomeAssistant, and is valid only for objects defined as switch, light or climate.
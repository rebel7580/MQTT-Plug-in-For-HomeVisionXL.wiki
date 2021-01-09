# Tips for Interfacing HomeVision with Home Assistant
This help discussing ways to connect Home Assistant to your HomeVision controller running HomeVisionXL.
Emphasis is primarily on using MQTT as the connecting method and assumes you have an MQTT broker running in your system.
## Basics of the HomeVisionXL MQTT plug-in
The MQTT plug-in provides support for monitoring and controlling of both HomeVision ("internal") objects via MQTT, and "External" devices such as ESP8266 based products running Tasmota [link here!] software.
This Help doesn't go into all the details of the MQTT plug-in. See [link!] for that.
### How the MQTT plug-in handles internal objects
The MQTT plug-in exposes internal objects to the MQTT system by _publishing _ STATE topics to report an object's state and by _subscribing_ to COMMAND topics that can control the internal object. Only internal objects included in the MQTT plug-in's "Int Objects" configuration screen are exposed.

When an exposed internal object changes state, it typicaly produces one or two (depending on options chosen in "Settings") MQTT messages:

`stat/topic/POWER ON` 

or

`stat/topic/RESULT {"POWER":"on","Dimming":"100}`

An internal object can be controlled by sending an MQTT message like this:

`cmnd/topic/POWER ON 50`

It's important to keep in mind that the above are examples, and there is significant variation in how all this is done, which can be taken advantage of when interfacing with Home Assistant.
### How the MQTT plug-in handles External Devices
The MQTT plug-in can track the state of and control external devices by _subscribing_ to STATE topics and _publishing_ command messages. Only external devices included in the MQTT plug-in's "Ext Devices" configuration screen are monitored.

When an external device changes state, it typicaly produces one or two (depending on device settings) MQTT messages:

`stat/topic/POWER ON` 

or

`stat/topic/RESULT {"POWER":"on","Dimming":"100}`

The MQTT plug-in can respond to these STATE messages in a number of ways such as changing flags or variables, running macros, executing procedures, or any combination of these. 

An external device can be controlled by sending an MQTT message like this:
`cmnd/topic/POWER ON 50`

It's important to keep in mind that the above are examples, and there is significant variation in how all this is done, which can be taken advantage of when interfacing with Home Assistant. For HA, this means that **virtual** external devices can be created and used to cause actions in HV.
## MQTT Auto Discovery
The MQTT plug-in provide an Auto Discovery feature that pushes discovery messages to HA for internal objects. INternal Objects are classified in the following ways:

### X-10, Light Objects
Defined as light entities.
`
homeassistant/light/HVXLb1d0d912ed315aad_C_9/config
{
        "unique_id": "HVXLb1d0d912ed315aad_C_9",
        "name": "C_9 Kitchen_Sink",
        "qos": 1,
        "retain": true,
        "device": {
                "identifiers": [
                        "HVXLb1d0d912ed315aad_C_9"
                ],
                "name": "C_9",
                "model": "HomeVision",
                "manufacturer": "CustomSolutions",
                "via_device": "HomeVisionXL"
        },
        "state_topic": "stat/KitchenSink/RESULT",
        "command_topic": "cmnd/KitchenSink/POWER",
        "payload_on": "ON",
        "payload_off": "OFF",
        "state_value_template": "{{ value_json.POWER }}",
        "brightness_command_topic": "cmnd/KitchenSink/POWER",
        "brightness_state_topic": "stat/KitchenSink/RESULT",
        "brightness_scale": 100,
        "brightness_value_template": "{{ value_json.Dimmer }}",
        "on_command_type": "brightness"
}
`




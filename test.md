

## Revision : 1.88
Date : 2020/11/2 18:47:22

- Fix incorrect object field when editing IR config
- Remove retain option from IR objects

## Revision : 1.87
Date : 2020/10/23 19:35:51

- Add IR objects

## Revision : 1.82
Date : 2020/10/17 21:33:56

### UI Changes:
- Change the way substitutions are made for "not allowed" characters for ``Copy Object to Topic, Name``.
- Add error dialog if an Internal object or external device name is ``sub``, ``unsub`` or ``pub``.
- Add ``Set To`` to external devices right-click menu

Standard Topic Changes:
- Added Templating for standard topics. Now the ``<`` and ``>`` can be in any position w.r.t the topic.
  Originally, a standard topic was ``<T>``; new variations: ``<>T``, ``T<>``, ``>T<``, ``><T``, ``T><``.
  This makes it easier to align HomeVision topic formats with other entities in your MQTT system.

### State Reporting Changes:
- Added option to output ``stat/topic/POWER`` and/or ``stat/topic/RESULT`` for internal objects. Originally, just ``stat/topic/POWER`` was output.
  Provides more flexibility for other entities in your system to parse results.
- Added option to include Dimmer keyword (for level) for ``stat/topic/RESULT`` payload for X-10 or Light objects.
  Provides more flexibility for other entities in your system to parse results.
- ``POWERx``: expand x from 1-9 to any number (for Tasmota devices with greater than 9 "relays").
- Remove subscription and processing of ``stat/topic/RESULT`` for external devices since not supported correctly as is.
  Use custom procedures instead.

### Helper Procedure Adds and Changes:
- Change public ``mqttcomm`` procedure to ``mqttComm``, but allow old name for backward compatibility.
- Change ``mqttComm`` to remove callback plug-in name as first argument. Make optional for backward compatibility.
- Change ``mqttComm`` w.r.t. log, retain, and callback arguments. **BREAKING** change when mqttComm is used to subscribe.
  Now allows user plug-ins to be independent of the MQTT plug-in, except for transport.
- Change public ``mqttlog`` procedure to ``mqttLog``. ``mqttLog`` allows user plug-ins to write to MQTT log.
- Add public ``topicTemplate`` procedure to provide templating to user plug-ins.
- Add a call to a public ``mqttReady`` procedure to report MQTT connection status to user plug-ins.

### Miscellaneous Changes:
- HVAC: Added other controls besides setpoint (Run/Hold, Off/Cool/Heat/Auto, FanAuto/FanOn).
- Fix up issues with objects sometimes reporting null levels.
- Update to version 2.0 of MQTT client: mqtt-2.0.tm. Current users MUST download mqtt-2.0.tm. Original mqtt-1.0.tm file is deprecated and can be deleted.
  
  This is a **BREAKING** change for plug-ins using callbacks: a ``retain`` argument is added, e.g.:
  
   ``   proc xyz {topic msg retain}  { ... }``
 
### General

Besides the two **BREAKING** cases, all other changes default to original behavior.

Significant updates have been made to the Help pages, so please review for more details on the above changes/additions.
(Either in plug-in help or the Github Wiki.)

## Revision : 1.139
Date : 2026/11/23 19:2:10

New:
- Added State_Class to discovery so Home Assistant can create statistical history for sensors:
  - temp (DTS) objects now have state_class = "measurement" as default.
  - state_class added as possible Description field attribute options.

Bug Fixes:
- Fix typo in hvac discovery that would cause hvac discovery to fail.

Improvements:
- In the Settings Tab, remove read-only restriction on Log Folder entry field. The field can now be edited directly instead of having to browse to the desired folder.
- In the Int Objects tab, improved X-10 sorting so X-10 IDs sort in correct numeric order.
- In the Pub/Sub tab, changed the Pub/Sub log window to do better highlighting when text is selected.

Documentation:
- Moved sections discussing plug-ins and TCL programming to the end of "How to Use Home Assistant Auto Discovery" to make it (slightly) easier for those not interested in programming plug-ins to navigate through the document.
- Removed some out-of-date text in "Tips for Interfacing HomeVision with Home Assistant" 

## Revision : 1.136
Date : 2025/8/21 21:41:23

Bug Fixes:

- Fix problem in "Int Objects" tab for missing I/O objects.
(due to changes in external I/O board configurations.) Now missing I/O objects are shown in red.
- Recover more gracefully when the HomeVision controller disconnects and reconnects.

Improvements:

- Support UTF-8 encoding of MQTT payloads. This may be necessary if the payload contains "special" characters. (E.g., "°").
  - Require UTF-8 encoding for discovery message payloads.
  - Add an encode option for mqttComm. 
  - Add options in Pub/Sub to encode payloads (Publish) and decode payloads (Subscribe). Add a label for the retain option as well.
  - Consistency changes to the way the MQTT plug-in responds to incoming status messages. See the "External Device Actions" table in Help.
- MQTT Discovery changes:
  - Add degree symbol for unit_of_measurements for temperature type objects in discovery.
  - Set "temp_unit" attribute according to the HomeVisionXL temperature scale for HVAC objects instead of hardcoded "F".
  - Reorganize Object Description attributes processing code. Now attributes "device_class", "unit_of_measurement", "min" and "max" are set if found in the variable's "Description" field, depending on object type.
  - Remove "-F/-f/-C/-c" extension of "dc:" attribute. Use "uom:[F|C|f|c|°F|°C|°f|°c]" attribute instead.
  <b>THIS IS A BREAKING CHANGE!! for those who may have used this option.</b>

## Revision : 1.133
Date : 2025/5/1 22:8:55

Bug Fix:

- For the "Pub/Sub" tab, fixed a bug where Pub/Sub Topics and Payloads that contained "special" characters (like space, braces, quotes, etc.) would fail to be restored properly when (re-)enabling the plug-in. This is most apparent with Topics that have spaces (like cmnd/Front Door/POWER) or Payloads with JSON formatted data.

Improvements:

- For the "Pub/Sub" tab, now all topics and payloads are saved, up to the 8-item limit for each, instead of just the last one used. I.e., the entire drop-down list is saved.
- For the "Int Objects" tab:
  - Added a selector for "Display All" or "Display Only Checked Objects". If "Display Only Checked Objects" is selected, then the object list only shows objects that match what is checked in the "Object Type List Enable" section. This is useful if the list has a large number of objects, where it might be difficult to find what you are looking for. "Display All" will show the entire list, as previously shown before this option was added.
<br>Checked objects in the "Object Type List Enable" section still control which objects are shown when adding/editing objects, as before.
  - Sorting by "Object Name" or "Topic" now sorts independant of object type, the same way sorting is done in the "Ext Devices" tab. This is a good way to see potentially related objects; e.g., a switch and a flag that tracks the switch's state (and having similar Names). Sorting by ID remains unchanged; object types are always grouped together first then sorted within those groups.
- Log MQTT Discovery messages if Logging is checked in the "Settings" Tab.

## Revision : 1.132
Date : 2024/5/13 23:46:50

- Add "View Frozen" message to Pub/Sub tab when log view is frozen.
- Gray out Freeze or Unfreeze view in pop-up depending on freeze state.

## Revision : 1.2 of mqtt-2.0.tm
Date : 2024/5/19 21:31:52

- Update to the lastest version of mqtt-2.0.tm. Fixes missed first msg issue.

## Revision : 1.131
Date : 2024/4/18 1:56:50

- Fix bug in Pub/Sub Publish that prevents publishing or updating dropdown list if initially blank.

## Revision : 1.130
Date : 2024/3/31 3:51:28

- Add option in Pub/Sub tab to set a user-defined timestamp string in the log. Default: %d-%T
- Changed some config variable names to use consistent naming convention. Bumped config version from 13 to 14. Otherwise, transparent to user.

## Revision : 1.129
Date : 2024/3/24 18:57:34

- Add drop-down lists for Pub/Sub Topic and Payload fields.
- Allow Pub/Sub Topics to use Standard form.
- Keep Pub/Sub Subscriptions even when Config window is closed.
- Add Log window for Pub/Sub related events.
- Add colored text to Topic entry fields to match colors in log.
- Add mqttStatus procedure for user plug-ins to check MQTT status.

## Revision : 1.124
Date : 2023/6/15 3:23:20

- Fix bug(s) in Pub/Sub retain code.

## Revision : 1.123
Date : 2023/5/27 4:30:15

- Fix variable clash with retain checkboxes in Pub/Sub tab

## Revision : 1.122
Date : 2023/5/20 0:55:45

- Add -log|-nolog|-retain|-noretain options to serial commands.
- Add retain checkboxes in Pub/Sub tab

## Revision : 1.118
Date : 2023/4/13 0:59:36

- Improve subscription handling (unsub from old subs)

## Revision : 1.117
Date : 2023/4/6 22:9:48

- Add Tab for publishing and subscribing,
- Make sendDiscovery available to other plugins.
- Change subscribe callback args to allow for future compatibility to the mqtt lib

## Revision : 1.114
Date : 2022/11/30 1:38:16

- Change External Device and Internal Object Config screens to NOT rewrite entire screen when getting updates from objects/devices, to avoid selection problems if states are changing rapidly.
- Remove log options when using Command option.

## Revision : 1.113
Date : 2022/11/18 3:5:27

- In Discovery, change "off" payload to be same as "on" payload for IR, Macro, SE, and PE. This lets certain HA buttons (as opposed to switches) work in toggle mode.
- In Discovery, stretch default ID field width to accomodate long IDs (e.g., Caseta & Zigbee devices).

## Revision : 1.112
Date : 2022/8/4 15:46:2

- Fix bug in topic/name sorting that causes error if there are no devices/objects.

## Revision : 1.111
Date : 2022/7/18 4:5:5

- Change HVAC HA discovery to use preset_mode instead of hold for Run/Hold, due to hold being deprecated in HA.
- Improve topic/name sorting for "Int Objects" Config screen.

## Revision : 1.109
Date : 2022/1/26 2:11:3

- Fix serious bug with trigger strings.
- Allow max, min setting for var_n.
- Set max, min values in discovery JSON as numbers instead of strings.

## Revision : 1.108
Date : 2022/1/24 22:55:0

- Add direct trigger string capabilty to cmnd/homevision.
- Add option for discovery of variable objects as "number" entities.
- Bug fix: X-10 and light objects: improve accuracy of setting discrete levels when set by a percentage.

## Revision : 1.107
Date : 2021/12/22 23:0:37

- Add support for macro, se, pe and timer objects.
- Fix bug where Dimming was reported for appliance modules via special "homevision" topic.
- Added HomeVision Event Log helper plug-ins mqtt_evlog.hap and netio_evlog.hap.

## Revision : 1.104
Date : 2021/6/9 1:22:13

- Fix mqttReady return values.
- Remove Caseta objects from built-in discovery (Caseta plug-in now provides).
- Add Public getDiscovery proc.
- Fix discovery object lists when some objects aren't defined.
- For triggers, add %m to map double quotes to single quotes in payload.

## Revision : 1.103
Date : 2021/4/6 17:54:9

- Fix error in Config screen if no external discoverable devices present.
- Safeguard against LWT flag being null.
- Don't show MQTT PINGREQ and RINGRESP in debug.

## Revision : 1.102
Date : 2021/3/27 19:36:59

- Discovery now uses "Command Prefix", "State Prefix" and "Power Postfix" from "Settings" to build topics instead of hard-coding these values.
- Discovery now detects all versions of standard topic templates, not just &lt;T&gt;.
- Added checkbox to control whether an object's entity is included in a object type device in Home Assistant.
- Use abbreviations for discovery variables to minimize size of discovery payloads.
- Other plug-ins that have discoverable devices (like Caseta) are no longer hard-coded in the Object Type list.
  Each such plug-in can now communicate its Object Type and corresponding device list to the MQTT plug-in,
  allowing for partial discovery selection of that type's devices.
- Use HomeVisionXL's "Temperature Scale" for unit_of_measurement for temp(DTS) objects.
- Fix bug where wrong object assigned to the DTS/temp update hook, causing DTS updates to be missed.
- Fix bug when copying HVAC name to topic.
- mqttReady proc now sends Normal Disconnect when plug-in disconnects from MQTT server.

## Revision : 1.99
Date : 2021/3/14 22:2:33
 :
- Add -exactstat option to mqttComm to always send a POWER stat regardless of power/result settings.
- Add -nodim option to mqttComm to force no Dimming key in RESULTS.
- Fix issues with running macros for external devices under various conditions.
- Fix "off" problem for HVAC objects (did not respond to an "off" command.)
- Add MQTT Home Assistant discovery

## Revision : 1.91
Date : 2020/12/28 17:44:25

- Fix Flag and Output objects causing error when receiving a cmnd message.

## Revision : 1.90
Date : 2020/12/10 16:10:32

- Fix Error caused by typo when adding new Output item (bug introduced in 1.82).
- Turn Result Dimming checkbox to off if Result is unselected.

## Revision : 1.88
Date : 2020/11/2 18:47:22

- Fix incorrect object field when editing IR config.
- Remove retain option from IR objects.

## Revision : 1.87
Date : 2020/10/23 19:35:51

- Add IR objects.

## Revision : 1.82
Date : 2020/10/17 21:33:56

#### UI Changes:
- Change the way substitutions are made for "not allowed" characters for ``Copy Object to Topic, Name``.
- Add error dialog if an internal object or external device name is ``sub``, ``unsub`` or ``pub``.
- Add ``Set To`` to external devices right-click menu

#### Standard Topic Changes:
- Added Templating for standard topics. Now the ``<`` and ``>`` can be in any position w.r.t the topic.
  Originally, a standard topic was ``<T>``; new variations: ``<>T``, ``T<>``, ``>T<``, ``><T``, ``T><``.
  This makes it easier to align HomeVision topic formats with other entities in your MQTT system.

#### State Reporting Changes:
- Added option to output ``stat/topic/POWER`` and/or ``stat/topic/RESULT`` for internal objects. Originally, just ``stat/topic/POWER`` was output.
  Provides more flexibility for other entities in your system to parse results.
- Added option to include Dimmer keyword (for level) for ``stat/topic/RESULT`` payload for X-10 or Light objects.
  Provides more flexibility for other entities in your system to parse results.
- ``POWERx``: expand x from 1-9 to any number (for Tasmota devices with greater than 9 "relays").
- Remove subscription and processing of ``stat/topic/RESULT`` for external devices since not supported correctly as is.
  Use custom procedures instead.

#### Helper Procedure Adds and Changes:
- Change public ``mqttcomm`` procedure to ``mqttComm``, but allow old name for backward compatibility.
- Change ``mqttComm`` to remove callback plug-in name as first argument. Make optional for backward compatibility.
- Change ``mqttComm`` w.r.t. log, retain, and callback arguments. **BREAKING** change when mqttComm is used to subscribe.
  Now allows user plug-ins to be independent of the MQTT plug-in, except for transport.
- Change public ``mqttlog`` procedure to ``mqttLog``. ``mqttLog`` allows user plug-ins to write to MQTT log.
- Add public ``topicTemplate`` procedure to provide templating to user plug-ins.
- Add a call to a public ``mqttReady`` procedure to report MQTT connection status to user plug-ins.

#### Miscellaneous Changes:
- HVAC: Added other controls besides setpoint (Run/Hold, Off/Cool/Heat/Auto, FanAuto/FanOn).
- Fix up issues with objects sometimes reporting null levels.
- Update to version 2.0 of MQTT client:`` mqtt-2.0.tm``. Current users MUST download ``mqtt-2.0.tm``. Original ``mqtt-1.0.tm`` file is deprecated and can be deleted.
  
  This is a **BREAKING** change for plug-ins using callbacks: a ``retain`` argument is added, e.g.:
  
   ``   proc xyz {topic msg retain}  { ... }``
 
#### General

- Besides the two **BREAKING** cases, all other changes default to original behavior.
- Significant updates have been made to the Help pages, so please review for more details on the above changes/additions.
(Either in plug-in help or the [Github Wiki Help](https://github.com/rebel7580/MQTT-Plug-in-For-HomeVisionXL/wiki/Help).)

## Revision : 1.69
Date : 2020/5/30 3:19:21

- Add Trigger feature. (Works best with Action plug-in version 1.3 or later.)
- Expose "Count/Cycle" feature and make customizable.
- Add ``<>`` to topic for new external devices as a reminder.
- ``Var as Flag`` now defaults to off.
- Improve gray-outs for various Var/Flag combinations.
- Change logging to recover from lost network-connected destinations.
- Ensure custom commands are always made Public.

## Revision : 1.63
Date : 2020/1/17 18:31:59

- Fix multiple command serial string processing.

## Revision : 1.62
Date : 2019/11/2 1:34:47

- Fix bug in ``setCmd`` that mixed response types.

## Revision : 1.61
Date : 2019/11/1 4:42:10

- Fix missing ramp argument when setting levels for custom lights.
- Add options to set response types of ``ON/OFF`` or just ``Level``.

## Revision : 1.60
Date : 2019/10/14 2:7:27

- Add missing ``hvPublic`` for ``mqttlog``.

## Revision : 1.59
Date : 2019/1/23 5:16:20

- When a Command procedure is set, the topic can now contain MQTT wildcards + and #.
- Added some input validation for the above (but it's not perfect!).
- Fixed: Changed device entries didn't always unsubscribe the old topic.
- Fixed: If a topic is set with a relay/switch number, the LWT topic mistakenly also has the relay/switch number.

## Revision : 1.58
Date : 2019/1/22 1:43:56

- Allow setting of log file extension via ``Settings`` screen.
- For devices, added an entry box to specify a custom procedure for handling received messages. This procedure should be defined and made public in another plug-in.
- For devices, added a checkbox to indicate if a Last Will and Testament (LWT) topic should be subscribed to, instead of assuming it for a standard topic. Still only valid for a standard topic.
- When transitioning to this release from an older one, the new LWT checkbox will default to SET for all devices with standard topics.
- Fixed bug where device numbers at end of topic were ignored.

## Revision : 1.55
Date : 2018/12/31 3:15:37

- Add subscription for ``RESULT`` as well as ``POWER``.
- Allow specifying ``retain`` for publish commands.
- Update netioaction and serial descriptions to reflect retain etc..

## Revision : 1.54
Date : 2018/10/14 20:2:5

- Add ``cmnd`` and ``pub`` to ``mttcomm``.
- Fix return codes for ``mqttcomm``.
- Update interface to caseta's netio for caseta  rev. 1.8 changes.
- Add test for ``mymqtt`` eq empty for corner cases.

## Revision : 1.51
Date : 2018/7/15 18:11:15

- Add ``mqttcomm`` proc for other plugins to use MQTT.

## Revision : 1.50
Date : 2018/4/12 15:47:19

- Better handling of errors due to inaccessable log file.
- Better handling of errors due to uninitialized object states during startup.

## Revision : 1.49
Date : 2018/3/27 16:55:3

- Add ``Retain`` option.
- Add support for multiple relays/switches in one device.
- Change startup hook to make init more reliable.

## Revision : 1.48
Date : 2018/3/8 21:45:11

- Fixed where external devices without a flag or var assigned didn't get updated at startup.
- Updated log error messages.
- Fixed double stat pub when a two-var increment crosses a 256 boundary.

## Revision : 1.46
Date : 2018/2/19 23:4:18

- Add per device/object logging.
- Fixed level reporting bug for x10/light on/toggle.
- Fixed incorrect state/level being saved when editing.

## Revision : 1.43
Date : 2018/2/11 18:22:36

- Fixed error caused by list update deselecting entry for edit.

## Revision : 1.42
Date : 2018/2/9 16:7:27

- Fixed Error when turning on an appliance module.
- Fixed double stat responses for applicance modules.

## Revision : 1.41
Date : 2018/2/8 22:43:43

- Fixed confusion with Inputs/Ouputs when Adding/Editing X10 I or O group objects.

## Revision : 1.40
Date : 2018/2/8 2:34:24

- Fix bug when toggling an x10 object.

## Revision : 1.39
Date : 2018/2/7 5:42:46

- Add immediate ``stat`` responses to object commands, even if no change.
- Additional changes for: Return ``ON/OFF`` instead of ``On/Off`` to be compatible with Tasmota devices.
- Fixed not always returning ``OFF`` instead of ``Off 0`` when reporting off status.
- Don't report levels when x10 device is defined as an appliance module.
- Constrain level percentages to allowed discrete values to avoid mismatches.
- Use EventHook to trigger initialization only after HVXL is ready to avoid startup issues.
- Put focus in ``Set To`` dialog to entry field.
- Improve topic match with received messages to avoid matching similar topics.
- Redo status processing to remove repetitious code.

## Revision : 1.38
Date : 2018/2/3 19:28:2

- Fixed issue where ``stat`` for vars not always reporting 2-byte values when option is set.
- Report ``on`` and ``off`` in uppercase.
- Report ``Unknown`` when light state not known (instead of "").

## Revision : 1.37
Date : 2018/2/2 1:21:25

- Changes to fully implement ``Var as Flag`` and ``Use two Vars`` options.
- Prevent underlying list to be changed while editing device/object.
- Make sure lists get refreshed at correct times.
- Fixed failure to trigger after changing serial prefix.
- At startup, only try to get updates for configured object types.
- Only send ``Off`` instead if ``Off 0`` for off state.
- Remove constraint on duplicate topics.
- Make error messages consistent for duplicate names.

## Revision : 1.36
Date : 2018/1/22 4:38:39

- Refine "cycle" behavior.
- Fixed object list when x-10 is not enabled.

## Revision : 1.35
Date : 2018/1/22 3:57:8

- Add analog, input, output objects.
- When no switch model type, show blank.
- Add in special``homevision/#`` topic for status.
- Save last tab viewed in Config.
- Misc code improvements.

## Revision : 1.34
Date : 2018/1/19 21:18:38

- Add DTS (temp) object.
- Limit HVAC setpoint values to 0-99.
- At startup, send status requests for external devices.
- When getting HVAC update, check all parameters for change, not just setpoint.
- Add ``Set to`` in right-click menu for objects.
- Gray out items in right-click menu that don't apply to that particular object.

## Revision : 1.33
Date : 2018/1/18 18:24:33

- Add ``Var as Flag`` option when configuring external device.
- Add setting var and hvac with payload ``on xx``.
- Move var and hvac values to ``Level`` column.
- Add "special case" payload of "cycle".
- Fixed var toggle to use correct current state.
- Make flag/var ids in external device list look the same as in object list.
- Improve the look of the "change" windows.
- Set object not-used id from 512 to 256.
- Simplify code when adding menus.
- Misc other internal improvements.

## Revision : 1.32
Date : 2018/1/13 5:16:33

- Fix delete issue that unsubscribed from wrong topic.
- Refined layout of ``Settings`` tab.
- Added images to all buttons.
- Save column widths.

## Revision : 1.31
Date : 2018/1/12 4:5:14

- Change some instances of "Device" to "Object" for internal.

## Revision : 1.30
Date : 2018/1/12 3:42:44

- remove id +256 shift for custom lights.

## Revision : 1.29
Date : 2018/1/12 1:58:9

- Add flag, var, hvac to internal objects.

## Revision : 1.28
Date : 2018/1/10 21:48:7

- Clear selection when entering Settings tab

## Revision : 1.27
Date : 2018/1/7 19:41:30

- Add QOS settings.

## Revision : 1.25
Date : 2018/1/3 3:0:39

- Redo X10/Light  update proc.
- Force x10 and Light updates from controller when first starting.
- For Netio gets, return on/off state.
- Improve reliability of some code.

## Revision : 1.24
Date : 2018/1/2 16:30:58

- Fix subrecv for custom lights.
- Simplify right-click code.
- Change validation to prohibit wildcards.
- Fix device delete.

## Revision : 1.23
Date : 2018/1/1 20:24:47

- Add two new potential topic slots to config database.
- Add in version 4 changes in loadconfig.

## Revision : 1.22
Date : 2018/1/1 20:5:53

- Allow a cmnd//power payload of ? to mean return status only (same as empty).
- Catch error return from publish if bad topic (``mqtt-1.0.tm``).
- Add in version 3 changes in loadconfig.
- Make config window resizable and save size.
- Fix bug in ``cfg_copy_x10`` when no ID present.
- Change foreground color of combobox to gray when disabled.
- Remove some old debug statements.

## Revision : 1.21
Date : 2017/12/31 2:12:51

- Use action plug-in instead of direct commands to get cmd queuing.
- Add model types.
- Add level setting and reporting.
- Add custom lights.
- Change switches in ``subrevc`` to use pre/postfixes.
- Remove old validation and refine it some more.

## Revision : 1.20
Date : 2017/12/29 6:14:26

- Fix bug in delete for x10 not working.

## Revision : 1.19
Date : 2017/12/28 19:57:21

- Add mqtt disconnect (from ``mqtt-1.0.tm``).
- Allow multiple X-10 devices with same topic.
- Validate: separate for names and topics.
- Allow hash in full topics.
- Trim brackets from topic when topic has spaces.

## Revision : 1.18
Date : 2017/12/22 19:14:47

- Fix netioaction bug for: add ability to send any MQTT msg via netio and serial.

## Revision : 1.17
Date : 2017/12/22 18:55:42

- Add ability to send any MQTT msg via netio and serial.

## Revision : 1.16
Date : 2017/12/21 3:3:32

- Baseline version.
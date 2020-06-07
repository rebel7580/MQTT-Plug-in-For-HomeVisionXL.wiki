<!-- $Revision: 1.21 $ -->
<!-- $Date: 2019/11/01 04:44:28 $ -->
<html>
<h1>MQTT Client Plug-in</h1>
<body>
<h2>Overview</h2>
The MQTT Client Plug-in provides a client interface to MQTT for HomeVision.
Its main purposes are to control MQTT enabled devices via the HomeVision Schedule or NetIO and
to control HomeVision objects by MQTT sources.
The MQTT interface has three distinct functions:
<ul>
<li>
For "External" MQTT-enabled devices (e.g., Sonoff switches with Tasmota SW),
the MQTT Plug-in acts as an MQTT controller.
The plug-in PUBLISHES <i>command</i> topics to these devices
to control them
and SUBSCRIBES to <i>status</i> topics from these devices to track their state changes.
Changes are tracked by Actions such as setting Flags or Variables and running Macros based on that status.
<li>
For "Internal" objects defined in HomeVision
(such as X-10 modules, flags, inputs, etc.),
the MQTT Plug-in acts as a "proxy" for them, essentially making them appear to be MQTT-enabled.
For each selected object, the plug-in 
SUBSCRIBES to a <i>command</i> topic
so it can be controlled
and
PUBLISHES a <i>status</i> topic when it changes state.
<li>
Generic MQTT topics can be sent from your schedule via serial commands or from NetIO, independent of any configured devices.
</ul>
While the client plug-in is designed to work easily with Tasmota based devices, using a similar topic and LWT structure,
other devices that follow different topic structures likely can be accommodated as well.
There is a lot of flexibility in the plug-in allowing support for many different situations.
<br>
<br>
<b>Note: To perform actions on internal objects, this plug-in uses the Actions Plug-in. The Actions Plug-in must be enabled to control internal objects.</b>
<h2> Supported MQTT Topics</h2>
<h3>Standard and Custom Topics</h3>
Topics can be assigned to devices either as abbreviated ("Standard") topics or full topics.
Standard topics follow the Tasmota structure, so only the unique sub-topic portion need be entered. Standard topics are indicated by enclosing the sub-topic with "&lt;" and "&gt;".
If a topic starts with a "&lt;", the appropriate prefix is automatically added.
If a topic ends with a "&gt;", the appropriate postfix is automatically added.
A "&gt;" may be followed by an optional index digit.
Prefixes and postfixes are defined in the <b>Settings Tab</b>. 
<br>
<br>
In fact, if a topic has only a "&lt;" OR a "&gt;", then only the appropriate
prefix OR postfix is automatically added.
Otherwise, the topic is used as-is without any additional portions prepended/appended to it.
Thus by not putting "&lt;" and "&gt;" around your topic,
you can use any topic structure you want.
However, the plug-in does not have built-in processing when receiving MQTT topics that don't follow the standard prefixes and postfixes. In these cases, you need to provide your own custom procedures. See <b>Custom Processing of Received Messages</b>.

<h3>Standard Command Topics</h3>
The following command topics are supported (using default prefixes and postfixes):
<pre>
        Full Topic     Payload
    cmnd/{topic}/POWER  ON
    cmnd/{topic}/POWER  ON {level}*
    cmnd/{topic}/POWER  {level}*
    cmnd/{topic}/POWER  OFF
    cmnd/{topic}/POWER  TOGGLE
    cmnd/{topic}/POWER  {empty}** 
</pre>
{topic} is defined during device configuration.
<br>
* Level is expressed as a percentage, 0-100.
For X-10 devices, it  is converted to the nearest discrete level supported.
<br>
** A payload of "?" will also work, for those external entities that don't allow an empty payload.
<br>
<br>
The plug-in <i>publishes</i> command topics to external devices.
Usually, after receiving one of these commands, an external device will publish its state.
The plug-in receives this report by <i>subscribing</i> to the state topic. (See next.)
An empty payload requests the device to publish its state without changing the state of the device.
<br>
<br>
HomeVision objects <i>subscribe</i> to command topics so that external entities can control them.
For a full list of Actions based on the received topic and payload, see
<!-- 
<a href="MQTT_Actions_int.html">Object Actions</a>
-->
[[Help: Object Actions|Help:-Object-Actions]]

<h3>Standard State Topics</h3>
For each external device, the plug-in <i>subscribes</i> to a state topic as follows:
<pre>
        Full Topic     
    stat/{topic}/POWER
</pre>
If received, the plug-in looks for a message of "on" or "off" and takes action according to the device's configuration.
For a full list of Actions based on the received topic and payload, see
<!-- 
<a href="MQTT_Actions_ext.html">External Device Actions</a>
-->
[[Help: External Device Actions|Help:-External-Device-Actions]]

<br>
<br>
When an internal object changes state, the plug-in will <i>publish</i> a state message to indicate the object's new state.

<h3>Last Will and Testament Topic</h3>
For each external device with a <i>standard topic</i>
that has "Subscribe to Last Will and Testament" checked,
the plug-in automatically <i>subscribes</i> to
a <i>Last Will and Testament</i> topic as follows:
<pre>
        Full Topic     
    tele/{topic}/LWT
</pre>
If received, the plug-in looks for a message of "online" or "offline".
<br>
<br>
If the topic is not in the form of a standard topic,
the "Subscribe to Last Will and Testament" checkbox has no effect.
<br>
<br>
LWT is not supported for internal objects.
<h3>Special "homevision" Topic</h3>
The MQTT plug-in automatically subscribes to:
<pre>
        Full Topic
    cmnd/homevision/#
</pre>
When a message is received in the form:
<pre>
        Full Topic                        Payload
    cmnd/homevision/{object type}/POWER  empty or "?"
    cmnd/homevision/POWER                empty or "?"
</pre>
for each defined object matching "object type"
(one of
x10, light, var, flag, hvac, temp, analog, input or output)
or for all object types if not specified, the plug-in will <i>publish</i> a state message for each object to indicate its current state.
Only those objects specified in the <b>Int Objects Tab</b> are reported.
This feature can be used by an MQTT entity to quickly sync up with HomeVision object states.
<br>
<br>
The only valid Payloads are empty or "?".
You cannot use this topic to <i>control</i> objects.
<h3>Special Counting Payload</h3>
The MQTT plug-in has special handling to provide a "counting" feature.
Certain MQTT messages will <i>increment</i> selected variable(s) each time the message is received. To activate this feature,
create either an external device or internal object with either one or two variables selected.
Then, in the "Count Payload Text" of the <i>Settings Tab</i>, enter the text you will use to indicate you want to "Count".
For external devices, receiving a "stat" or "tele" "POWER" message that has its first word in the payload matching "Count Payload Text" will cause the selected variable(s) to increment.
For internal objects, a "cmnd" "Power" message will do the same.
<br>
<br>
For example, if "Count Payload Text" is set to "CYCLE", and an internal object is created with Var-100 and Var-101 assigned to it but re-named "Watchdog",
then when the following is received:
<pre>
    cmnd/Watchdog/POWER CYCLE
</pre>
Var-100 and Var-101 are incremented.
<br>
<br>
Note: Other messages that would set variables assigned to this topic will continue to do so.
You can use this to advantage; sending a "cmnd" "POWER" message with a payload of "0" would "reset" the variables so subsequent "Count" messages would start from zero.
<h2>Configuring Devices</h2>
<h3>Ext Devices Tab</h3>
This tab contains a list of supported external devices.
<ul>
<li>
<i>Device Name</i> is the name of the device for use by serial and NetIO commands.
It must be unique among both external and internal device names.
See below for Name rules.<li>
<i>Topic</i> is the topic used for publishing and subscribing.
See below for Topic rules.
<li>
The <i>Flag/Var</i> column shows the Flag (FL-#) or Variable (VA-#) assigned to the device.
If none is assigned, a "-" will show.
<li>
The <i>Macro</i> column shows the Macro(s) assigned to the device in the form {on macro#}/{off macro#}.
If no macro is assigned, a "-" will show. 
<li>
The <i>State</i> column will usually show "On" or "Off", depending on the reported state of the device.
If the payload was an number, its value, potentially masked and/or truncated, will be displayed.
When the state has not (yet) been reported, a "-" will show.
<li>
For each device, its row will be displayed in RED text if the device is reported as "off line" by an LWT message.
However, if an "on Line" LWT or a POWER state message is received,
the row will display in BLACK text.
<li>
Rows can be sorted in ascending or descending order by <i>Device Name</i> or <i>Topic</i> by clicking on the column header. 
</ul>
<i>New/Edit/Delete External Devices</i>
<ul>
<li>
To enter a new device, click the "New" button, and start with the <i>Topic</i>.
<ul>
<li>
Topics are case-sensitive!
<li>
A "Standard" topic, for which prefix and postfix substitution is performed (see <b>Settings Tab</b>),
is indicated by enclosing it in "&lt;" and "&gt;".
E.g., "<{topic}>".
<i>This should be your default method for specifying topics.</i>
To help with this, a new device will have "<>" already inserted in the topic field.
(You can delete or modify it as needed.)
An external device with this form of topic will publish a "turn on" command like this:
<pre>
    cmnd/{topic}/POWER  ON
</pre>
<li>
Topics can contain multiple levels, indicated by "/", but should not start or end with a "/".
<li>
A topic with <i>default</i> processing of received messages should not contain "#" or "+" MQTT wildcards, since it is used both to subscribe and publish and wildcards are not allowed in published topics.
<li>
A topic with <i>custom</i> processing of received messages MAY contain "#" or "+" MQTT wildcards, since it will only be subscribed to.
Use of wildcards should adhere to the MQTT standards.
However, care should be taken when using them. It's probably a bad idea to have "#" as a topic, as it will subscribe to EVERYTHING!
<li>
To accommodate certain Sonoff-Tasmota devices that have multiple relays or switches, a single digit can follow the "&gt;" postfix indicator to specify the relay or switch.
For example, an external device set with a topic of
<pre>
    &lt;FloorLamp&gt;2
</pre>
will respond to the following message:
<pre>
    stat/FloorLamp/POWER2 On
</pre>
<li>
<i>Device Names</i>, not topics, are used by NetIO and serial commands to publish commands to MQTT devices.
If the "topic" is simple and descriptive, it can be copied to the <i>Name</i> field.
If the "topic" is multi-level, <i>Name</i> must be simpler.
<i>Name</i> cannot contain "&lt;", "&gt;", "/" or spaces.
Alphanumeric and the underscore are the only allowed characters.
<i>Device Name</i> cannot be "pub", "sub" or "unsub"; these are reserved keywords for sending generic MQTT messages.
<li>
There is some validation of the <i>Topic</i> and <i>Device Name</i> fields to enforce the above rules and to avoid name duplication, but it may not be perfect.
<li>
For each device, an HV Flag or Variable can be assigned. 
Assigning a Flag or Variable is optional.
There is no checking to make sure a Flag or Variable is not used more than once.
<li>
If a variable is selected, two additional options are available.
<ul>
<li>
"Use Variable as Flag" treats the variable as a flag with its value being either a "0" (off) or "1" (on). If a value is received instead of "on" or "off", if it is "odd" it represents "on" and if "even" it represents "off". The variable will be set  to "0" or "1" accordingly.
<li>
If "Use Variable as Flag" is NOT selected, then "Use Two Variables"
can be selected.
If it is, any value received in a stat message will be written to two variables as a 2-byte number. I.e., the LSB will be written to the specified Variable, and the MSB written to the specified Variable + 1.
If the option is not selected, the received value is written as a 1-byte number to the specified Variable.
<br>
<br>
Note: When "Use Variable as Flag" is not selected, Payloads with "on" or "off" do not cause any Actions, except for updating the "State" display.
</ul>
<li>
Macros can be assigned for "On" and "Off" states.
The same macro can be assigned to both states, or different macros can be assigned.
You can also assign a macro to just one of the states, leaving the other set to "None".
<li>
If you wish to have custom processing of received messages or triggers for this topic, select the appropriate mode and enter command/triggers.
See <b>Custom Processing of Received Messages</b> for details.
<li>
Check "Subscribe to Last Will and Testament" to subscribe standard topics to LWT.
If the topic is not in the form of a standard topic,
this selection has no effect.
<li>
Choose whether to log MQTT messages sent or received by this device.
<li> Click "OK" to save your edits,
or "Cancel" to discard them.
</ul>
<li>
Devices can be edited by clicking the "Edit" button.
This brings up the same window used for adding a new device.
<li>
Use the "Delete" button to delete a device.
When a device is deleted, the plug-in unsubscribes to any topics related to that device.
<li>
When "Done" is clicked, devices with standard topics are subscribed to their state and LWT full topics.
Devices with custom topics are subscribed only to the topic as-is.
<i>You must click "Done" for any of your changes to become effective!</i>
</ul>

<h3>Int Objects Tab</h3>
This tab contains a list of supported internal objects.
These can be any of: X-10, Custom Lights, Flags, Variables, Inputs, Outputs, Digital Temperature Sensors, Analog Inputs, or HVAC.
<ul>
<li>
<i>ID</i>
is the internal object ID.
X-10 object IDs show with their A-P house/unit code format.
Input and Output object IDs have an "I" or "O" prepended to their usual A-Q codes to distinguish them from X-10 ids.
Other objects show using a "Fake" code of the first two letters of their standard HV object type name. For example, Custom Lights show as "LI".
<li>
<i>Object Name</i> is the name of the object for use by serial and NetIO commands.
It must be unique among both external and internal names. It can be the same as the topic, but cannot contain "&lt;", "&gt;", "/" or spaces.
Alphanumeric and the underscore are the only allowed characters.
<i>Object Name</i> cannot be "pub", "sub" or "unsub"; these are reserved keywords for sending generic MQTT messages.
<b>N.B.:</b> HomeVision allows duplicate names among objects, so some modification to the suggested default names will be necessary to achieve uniqueness in the object lists.
<li>
<i>Topic</i> is the topic used for publishing and subscribing.
Topic rules are the same as external devices with default processing (i.e., no MQTT wildcards).
<li>
The <i>State</i> column will show the reported state of the object.
The auto reporting feature for objects must be turned on, or your schedule must explicitly send updates for this to work.
When the state has not (yet) been reported, a "-" may show.
Variables always show a "-" for the state.
<li>
<i>Level</i> shows the reported object level or value as appropriate.
X-10 and Light objects show their level in percent, while Variables show their value.
<li>
Rows can be sorted in ascending or descending order by <i>ID</i>, <i>Object Name</i> or <i>Topic</i> by clicking on the column header.
When sorting by ID, object types are always grouped together and sorted within those groups by ID.
</ul>
<i>New/Edit/Delete Internal Objects</i>
<ul>
<li>
To enter a new object, Click the "New" button and start by selecting an object from the drop-down list.
Objects included in the list are those that have been checked in the
"Object Type List Enable" section of the <b>Int Object Tab</b>.
<ul>
<li>
If a variable is selected, two additional options are available.
<ul>
<li>
"Use Variable as Flag" treats the variable as a flag with its value being either a "0" (off) or "1" (on). If a value is received instead of "on" or "off", if it is "odd" it represents "on" and if "even" it represents "off". The variable will be set  to "0" or "1" accordingly.
<li>
If "Use Variable as Flag" is NOT selected, then "Use Two Variables"
can be selected.
If it is, any value received in a stat message will be written to two variables as a 2-byte number. I.e., the LSB will be written to the specified Variable, and the MSB written to the specified Variable + 1.
If the option is not selected, the received value is written as a 1-byte number to the specified Variable.
</ul>
<li>
If an X-10 object is selected, then choose a Model.
Model is used to determine how level changes are done.
<li>
Clicking "Copy Object to Topic, Name" will populate the Topic and Name fields with an appropriate version of the object name.
You can modify these fields to whatever you want, keeping in mind the rules above for topics and object/device names.
<br>
<br>
More than one object can have the same topic. This allows a single incoming command to control several objects.
However, note that if a single topic is assigned to multiple objects, when ANY of those objects changes state, the same status message is published so that any external client that might be subscribed to the status message won't be able to tell which object changed state.
<br><br>
An exception to this is if different index numbers are appended to the topic, in which case each will act and report independently.
<li>
Choose whether you want object status messages sent with the "retained" flag set.
The retain flag will cause most brokers to "remember" the status and send it to any client that later subscribes to the status topic.
<li>
Choose whether to log MQTT messages sent or received by this device.
</ul>
<li>
Objects can be edited by clicking the "Edit" button.
This brings up the same window used for adding a new object.
<li>
Use the "Delete" button to delete an object.
When a object is deleted, the plug-in unsubscribes to any topics related to that device.
<li>
When "Done" is clicked, objects with standard topics are subscribed to their command full topics.
Objects with custom topics are subscribed only to the topic as-is.
<i>You must click "Done" for any of your changes to become effective!</i>
</ul>

<h3>Settings Tab</h3>
<ul>
<li>
Prefixes and Postfixes can be set for "standard" topics.
The defaults conform to the Tasmota structure.
However, they can be changed if necessary.
<li>
If desired, enter the "Count" payload text.
Leave blank if not used.
<li>
"MQTT Broker web/IP Address" defaults to "localhost" which should work if your MQTT broker is on the same (Linux) computer as HomeVisionXL.
If it doesn't work, or the broker and HomeVisionXL are on different computers,
change it to the MQTT broker's domain or explicit IP address.
<li>
"MQTT Broker Port" defaults to "1883" and probably won't need to change.
<li>
QOS values for Publish and Subscribe messages can be set for brokers that do not support the defaults of QOS 1 for Publish and QOS 2 for Subscribe.
<li>
If a username and password is used to log into the broker, check the "Use Username/Password" box and then fill in the username and password.
<li>
Select the type of device state response for "stat" MQTT messages.
Responses can be either the "OFF"/"ON"/"ON {level}" format or strictly "{level}", i.e., 0-100.
Response type can be set separately for appliance modules and all others (standard X-10, PCS, custom Lights, etc.).
<li>
If logging is desired, check "Create log file".
Doing so will display an entry box for the folder for the logs.
Log files will be created in this folder.
You can enter the folder name directly, or click the "..." button to browse to or create it.
To keep file sizes to a reasonable length, a new file is created each day there is logging information.
The file name is "MQTTLogYYMMDD", with an extension determined by "Log File Extension".
If "Log File Extension" is empty, the file will have a ".txt" extension if HomeVisionXL is running in Windows,
and no extension if running in Linux.
<ul>
<li>
Only "Publish" messages for devices/objects that have their "Log sent messages" or "Log received messages" options checked are logged.
This includes messages sent via the "right-click" menu, serial or NetIO.
<li>
"Subscribe" and "Unsubscribe" messages are not logged.
<li>
Received messages to "cmnd/homevision/#" are always logged.
However, responses to this command are determined by the affected objects' settings.
</ul>
<li>
"Netio string", "Serial string prefix string", and "Serial string terminator character(s)" are set to reasonable defaults and probably don't need to be changed, except in the rare case that they conflict with other plug-ins.
</ul>
<h2>Responding to External Device State Changes</h2>
Refer to 
<a href="MQTT_Actions_ext.html">External Device Actions</a>
<!-- [Help: External Device Actions](https://github.com/rebel7580/MQTT-Plug-in-For-HomeVisionXL/wiki/Help:-External-Device-Actions)
-->
for responses to received messages.
<br>
<br>
Note that an assigned Flag or Variable is always updated before the macro is run.
<h2>Controlling Devices</h2>
<h3>Device/Object Display Area</h3>
Right-clicking on a line in the Device/Object Display Area
will bring up a menu from which you can select "On", "Off", "Toggle", and "State", with the addition of "Set to" for internal objects.
One or more of these items may be grayed out if not appropriate for the object type.
When selected, for standard topics, the corresponding <i>command</i> topic is published. (See <b>Standard Command Topics</b> above).
<br>
<br>
For external devices, this typically will make its way through the MQTT broker to the external device which would then act on the command.
For external device topics that are not standard, or at least missing the leading "&lt;", the topic will be published "as-is", with the appropriate payload.
Since the plug-in will have subscribed to this topic, the message will be sent right back to the plug-in from the broker.
<br>
<br>
For internal objects, 
the corresponding command topic is published in the same manner as external devices.
(Some object types "interpret" the selection depending on its capability. For example, clicking "On" for a flag translates to SET, while "Off" translates to CLEAR.)
<i>No action is taken directly on the internal object.</i>
Only a cmnd messages is sent out.
However, since the internal object has <i>subscribed</i> to the command topic,
the MQTT broker will send it right back to the plug-in,
which will then set the object to the requested state.
If the command topic causes an object state change, the plug-in completes the sequence by publishing a state topic showing the new state.
Here's a sequence chart example that might make it more clear:
<pre>    HomeVision              Plug-in                   MQTT Broker
                       Select X-10 object "Den"
                        and click "Toggle"                   
                       cmnd/den/POWER TOGGLE ---&gt;
                                             &lt;--- cmnd/den/POWER TOGGLE
                   &lt;--- HV cmd to toggle Den
    sends X-10 cmd
     to toggle Den    
                   ---&gt; stat/den/POWER       ---&gt;
</pre>

<h3>Serial Control</h3>
MQTT devices can be controlled within a schedule via serial commands which take the form:
<pre>
    mqtt: {device/object name} {command};
</pre>
For example, to toggle a device <i>named</i> "sonoff1",
the serial command would be:
<pre>
    mqtt: sonoff1 toggle;
</pre>
"mqtt:" is whatever the "Serial string prefix" is defined as.
":' is whatever the "Serial string terminator character(s)" is defined as.
"toggle" or "2", "on" or "1", "off" or "0", and "state" are allowed.
X-10 and Custom Lights can be set to a level by using "on {level}". E.g.,
<pre>
    mqtt: den on 50;
</pre>
The device <i>name</i> is case-insensitive when matching a device <i>name</i> in the Device list.
The <i>command</i> portion is converted to lower case before being sent.
<br>
<br>
Note: Device <i>names</i> are limited to alphas, numbers and the underscore.
<br><br>Note: While serial commands from the schedule work for internal objects as well as external devices, it may make more sense to just set the internal object directly in the schedule.
In either case, the plug-in will publish a state change topic if the state actually changed.
<h3>NetIO</h3>
MQTT devices can be controlled via NetIO using a "netioaction" command in the NetIO application.
For example, to have a button set up to toggle a device <i>named</i> "sonoff1",
the button's <i>sends</i> attribute would be set to:
<pre>
    sends:  netioaction mqtt sonoff1 toggle
</pre>
"mqtt" is whatever the "Netio string" is defined as.
"toggle" or "2", "on" or "1", "off" or "0", and "state" are allowed.
<br>
<br>
The device <i>name</i> is case-insensitive when matching a device <i>name</i> in the Device list.
The <i>command</i> portion is converted to lower case before being sent.
<br>
<br>
The state of the device can get retrieved by:
<pre>
    reads:  get mqtt sonoff1
</pre>
The <i>get</i> command will return the object's state string, depending on the state of the device.
<br>
<br>
Note: This is a "convenience" command, since it actually just reads the state of the Flag or Variable associated with an external device,
or the state of an internal object.
For external devices, if no flag or variable are associated, an empty string is returned.
If the device's state has not yet been reported, the last value of the Flag or Variable will be returned.
<br>
<br>
Also note that this command is essentially the same as the more direct gets:
<pre>
    reads:  get var state var#
</pre>
or
<pre>
    reads:  get flag state flag#
</pre>
or
<pre>
    reads:  get x10 state id#
</pre>
except that no NetIO Custom Returns processing is done.
So the direct object gets are probably better to use then the MQTT versions.

<h3>Sending Generic MQTT Messages</h3>

In addition to the external and internal device/object specific MQTT messages,
the plug-in allows generic MQTT messages that may or may not be related to any configured device.
This gives freedom to send anything necessary without tying messages to specific configured devices.
Generic messages can be sent by either NetIO or serial commands.
<br>
<br>
Note that this is most useful for publishing topics.
While subscribing to a topic is possible, at this time, there is no valid function to process any published MQTT message to that topic.
<br>
<br>
Generic MQTT messages can be sent within a schedule via serial commands and take the form:
<pre>
    mqtt: pub {topic} {payload};
    mqtt: sub|unsub {topic};
</pre>
For "pub" commands, if the last word in the payload is "retain",
the command is sent with the MQTT retain flag set.
<br>
<br>
Examples:
<pre>
    mqtt: sub tele/somedevice/state;
    mqtt: unsub tele/somedevice/state;
    mqtt: pub "cmnd/living room/POWER" some payload info;
    mqtt: pub "cmnd/living room/POWER" some payload info retain;
</pre>
Note: If a topic has spaces, the entire topic should be enclosed in double-quotes or braces {}.
<br>
Note: Double-quotes or braces are NOT necessary for any spaces in the payload portion.
<br>
<br>
Generic MQTT messages can be sent via NetIO using a "netioaction" command in the NetIO application in a similar way as serial commands.
<br>
<br>
Examples:
<pre>
    sends:  netioaction mqtt sub tele/somedevice/state
    sends:  netioaction mqtt unsub tele/somedevice/state
    sends:  netioaction mqtt pub {cmnd/living room/POWER} some payload info
    sends:  netioaction mqtt pub {cmnd/living room/POWER} some payload info retain
</pre>
Note: For NetIO, a topic with spaces must be enclosed by braces {}.
Double-quotes are not allowed due to the way NetIO handles arguments of the netioaction command.

<h3>Sending MQTT Messages from another Plug-in</h3>

Other plug-ins can interface with the MQTT plug-in via the mqttcomm proc.
The calling plug-in should import the command via:
<pre>
    hvImport mqttcomm
</pre>
The mqttcomm proc has the following format:
<pre>
    mqttcomm {type} stat|cmnd &lt;{topic}&gt;|{topic} {payload}
    mqttcomm {type} sub|unsub &lt;{topic}&gt;|{topic}
    mqttcomm {type} pub {topic} {payload}
    
</pre>
"type" is the name of the calling plug-in.</dd>
<br>
<br>
"topic" can either be enclosed in "&lt;&gt;" or not. If enclosed in "&lt;&gt;", MQTT's standard pre- and post-fixes will be added to create a full topic.
Otherwise, a topic with no enclosing "&lt;&gt;" is used as-is, without adding the standard pre- and post-fixes, essentially creating generic MQTT messages.
<br>
<br>
A "stat" or "cmnd", when used with a topic with no enclosing "&lt;&gt;", ignores the "stat" or "cmnd" and is the same as using "pub".
<br>
<br>
When the &lt;{topic}&gt; form is used with "sub" or "unsub", a "cmnd" pre-fix is assumed.
To subscribe or unsubscribe to a "stat" type topic, use the topic without the &lt;&gt;.
<br>
<br>
<b>Caution:</b>
Make sure when subscribing to a topic that the topic is unique to any other in your system, especially <i>Internal Objects</i>.
Otherwise multiple, possibly conflicting, responses may occur to status requests (via "cmnd/topic/POWER ?" for example).
<br>
<br>
For topics with no enclosing "&lt;&gt;", if the topic contains spaces, the topic should be enclosed in double-quotes.
<br>
<br>
"payload" is the MQTT message payload and is valid only for "cmnd", "stat" and "pub" actions.
Double-quotes or braces are NOT necessary for any spaces in the payload portion.
If the last word in the payload is "retain",
the command is sent with the MQTT retain flag set.
<br>
<br>
The mqttcomm proc returns an empty string if mqtt is not ready.
This can be used to trigger retries until MQTT is ready.
<br>
<br>
The mqttcomm proc returns 0 if the type, action or topic is missing or NULL,
or if there is no payload for a cmnd or stat command.
<br>
<br>
The mqttcomm proc returns 1 for a successful operation.
<br>
<br>
Examples:
<pre>
    mqttcomm caseta sub &lt;utilityroom&gt;                   subscribes to cmnd/utilityroom/POWER
    mqttcomm caseta unsub stat/utility/power            unsubscribes to stat/utilityroom/power
    mqttcomm caseta stat &lt;utilityroom&gt; on               publishes stat/utilityroom/POWER on
    mqttcomm caseta cmnd &lt;utilityroom&gt; on               publishes cmnd/utilityroom/POWER on
    mqttcomm caseta stat "cmnd/living room/state" on    publishes cmnd/living room/state on
    mqttcomm caseta pub "cmnd/living room/state" on     publishes cmnd/living room/state on
</pre>
<i>Notes on the "sub" form of mqttcomm</i>
<br>
<br>
When something subscribes to a topic, the assumption is that some action should be taken when a message with that topic arrives.
So how is that handled when a plug-in uses <i>mqttcomm</i> to subscribe to a topic?
<br>
<br>
If a standard topic is used,
then a subscription to a "cmnd/topic/POWER" is made.
When received, this topic means either report back the current device state,
or change the device state based on the payload.
That means that when the MQTT plug-in receives the message, it must communicate with the subscribing plug-in to complete the response.
It does this by using the subscribing plug-in's <i>netio</i> and <i>netioaction</i> procedures.
<br>
<br>
If the message is "cmnd/topic/POWER" with an empty (or "?") payload,
the subscribing plug-in's <i>netio</i> is called requesting "status".
The results are published as a state message. in the case of the first example above, the message would be:
<pre>
    stat/topic/POWER ON 100
</pre>
If the message contains a payload, some action is needed,
so the payload is sent to the subscribing plug-in using it's <i>netioaction</i> procedure.
<h3>Custom Processing of Received Messages</h3>

Sometimes a topic may not fit the standard forms supported by the plug-in, or the actions taken (setting flags, variables and running macros)
may not be powerful enough.
There are two methods that provide more advanced processing:
<ul>
<li> 
Custom commands - Create a plug-in and define a command to run when a topic is received;
<li>
Triggers - Send trigger strings to HomeVisionXL or plug-ins.
</ul>
<h4>Custom Commands</h4>
If you wish to have custom processing of received messages for a topic,
click "Command" and enter a procedure name in the "Command" field.
<br>
<br>
Note: If "Command" is selected,
the "Flag/Var", "On Macro" and "Off Macro" fields are ignored.
However, you can instead use the action command in your procedure
to do what you want with flags, vars, macros, etc..
<br>
<br>
<b>CAUTION:
<i>There is little validation of the name of the custom procedure.
Care should be taken to avoid any standard TCL procedure names
as inadvertently using an existing procedure name may result in abnormal behavior!
</i></b>
<br>
<br>
The procedure must be defined in another enabled plug-in, 
and must be made public via the "hvPublic" command.
A plug-in can contain several different procedures that are called by different messages.
<br>
<br>
The procedure will be called like this:
<pre>
    procedure_name topic payload
</pre>
Example:
<br>
<br>
Suppose we have a device (named BathHumidity) running Tasmota software with a AM2301 temperature/humidity sensor attached , and we want to turn on a ventilator fan (named BathFan) when the humidity gets high (&gt;70) and turn it off when it is low (&lt;55).
We would get periodic MQTT tele reports like this:
<pre>

    tele/BathHumidity/SENSOR {
        "Time":"2020-05-20T15:13:25",
        "Switch2":"OFF",
        "AM2301": {
              "Temperature": 75.0,
              "Humidity": 82.0
        },
        "TempUnit": "F"
    }

</pre>
(The JSON payload is expanded here for readability.)
<br>
<br>
In the <b>Ext Devices Tab</b>, add an external device for the humidity sensor with a full topic of
<pre>
    tele/BathHumidity/SENSOR
</pre>
The MQTT plug-in will explicitly subscribe to this topic instead of the normal standard state topics.
Click "Command" and set the <i>Command</i> entry field to "humid".
Click "OK" to save this entry.
<br>
<br>
Add another external device for the fan with a standard topic
<pre>
    &lt;BathFan&gt;
</pre>
so that it will report status
in the standard way, like this:
<pre>
    stat/BathFan/POWER ON
</pre>
Click "Command" and set the <i>Command</i> entry field to "bathfan".
Click "OK" to save this entry.
<br>
<br>
Don't forget that you must Click "Done" for your changes to be effective!
<br>
<br>
Create a plug-in containing the following:
<pre>
    tcl::tm::path add [file dirname [info script]]
    package require json 1.0

    hvImport mqttcomm
    
    hvPublic humid
    proc humid {topic payload} {
        global fanStatus
        if {$payload eq ""} return
        if {[catch {::json::json2dict $payload} status]} return

        set humidity [dict get $status AM2301 Humidity]
        if {$humidity &gt; 70 && !$fanStatus} {
            mqttcomm humid pub "cmnd/BathFan/POWER" on
        }
        if {$humidity &lt; 55 && $fanStatus} {
            mqttcomm humid pub "cmnd/BathFan/POWER" off
        }
    }
    
    hvPublic bathfan
    proc bathfan {topic payload} {
        global fanStatus
        if {[lindex [split $topic "/"] end] eq "POWER"} {
            if {$payload eq "ON"} {
                set fanStatus 1
            } elseif {$payload eq "OFF"} {
                set fanStatus 0
            }
        }
    }
</pre>
Procedure <i>humid</i> is called whenever a humidity status message is received. It processes the JSON status message to get the humidity and turns the fan on or off depending on the humidity level.
<br>
<br>
Procedure <i>bathfan</i> is called whenever a state message from the fan switch is received. It tracks the state of the fan so <i>humid</i> only turns the fan on/off if it is not already.
In reality, <i>bathfan</i> isn't necessary, as turning on the fan while it is already on does no harm. It's here mainly as an example of how to set up a command.
<h4>Triggers</h4>
For those not comfortable with creating custom procedures, Triggers are a way to get a little more processing power without coding.
Works well for sequential actions that don't require decision making.
<br>
<br>
Instead of a command procedure, you enter serial trigger strings to do what you want. A serial trigger string can be one or more "built-in" HomeVisionXL strings and/or serial strings supported by existing plug-ins.
<br>
<br>
Note: Like "Command",
the "Flag/Var", "On Macro" and "Off Macro" fields are ignored.
However, you can instead use the action command in your trigger(s)
to do what you want with flags, vars, macros, etc..
<br>
<br>
To use Triggers, select "Trigger". 
Once selected, the "Topic Type" options are available. 
<br>
<br>
Selecting "Standard" is used with standard topics
(generally, those of the form &lt;topic&gt;),
so "stat" messages with payloads of "on", "off","on {level}" and "{level}" are available.
If "All" is selected, then only one trigger entry is provided, and this is run regardless of the payload.
If "On/Off" is selected, there are separate entries for the "on" and "off" states. However, one of the two fields can be empty, which means that nothing will happen for messages received with that state.
A payload of "0" or "on 0" implies "off".
<br>
<br>
Selecting "Custom" should be used for topics that don't adhere to the "standard" topic model, and hence can't be guaranteed an "on/off" payload.
Only one trigger entry is available and is run regardless of the payload contents.
<br>
<br>
The following special character strings will cause substitutions for every occurrence in a trigger string(s).
(Note: %X, %P, %E, %L don't make sense for "Custom" trigger strings, but, if used, will result in a "0" being substituted.)
<dl>
<dt>%X</dt>
<dd>Substitute a received 0-100 level scaled to 0-16 (standard <b>X</b>10).</dd>
<dt>%P</dt>
<dd>Substitute a received 0-100 level scaled to 0-31 (<b>P</b>cs).</dd>
<dt>%E</dt>
<dd>Substitute a received 0-100 level scaled to 0-63 (dir<b>E</b>ct to level).</dd>
<dt>%L</dt>
<dd>Substitute a received 0-100 <b>L</b>evel unscaled.</dd>
<dt>%O</dt>
<dd>Substitute the t<b>O</b>pic.</dd>
<dt>%M</dt>
<dd>Substitute the entire payload  (<b>M</b>essage) unmodified.
<dt>%D</dt>
<dd>Substitute the current <b>D</b>ate in the form YYYYMMDD.</dd>
<dt>%T</dt>
<dd>Substitute the current <b>T</b>ime in the form HH:MM:SS.</dd>
</dl>
<br>
<br>
Examples:
<br>
<br>
Play a sound file and run a program when the topic is received.
This example shows how two separate "built-in" triggers can work together in one trigger string. 
(Assumes that the sound and program functions are working on your system.)
<br>
<pre>
Options: Custom. 

Trigger:
    Play wav file "alarm"  Run program "sendtext"
</pre>
<br>
Write a daily log file. (This may be redundant, as the MQTT plug-in has logging capability in other forms, but shows what can be done.)
<pre>
Options: Standard, All.
 
Trigger:
    write to file "filename%D" "%T: %O:%M"
</pre>
<br>
<i>The following examples require action plug-in version 1.3 or greater.</i>
<br>
<br>
Turn on/off other lights to same level as triggering device.
<br>
<pre>
Options: Standard, On/Off. 

On Trigger:
    action: x10 pcslevel c12 %P, x10 level a3 %X;

Off Trigger:
    action: x10 off c12, x10 off a3;
</pre>
<br>
Tune a TV to a channel using IR.
(Select cable input to TV, then tune a channel with a .5 second delay between digits.)
<br>
<pre>
Options: Standard, On/Off. 

On Trigger:
    action: ir transmit 28 1,ir transmit 114 1,wait for 500,ir transmit 116 1;

Off Trigger:
    {empty}
</pre>
<br>
Tune a TV to a channel on a streaming service.
(Turn on TV, .5 second delay for TV to turn on, select streaming device input, then select streaming channel.)
This example shows how two separate plug-in triggers (action and roku) can work together in one trigger string.
<br>
<pre>
Options: Standard, On/Off. 

On Trigger:
    action: ir transmit 2 1,wait for 500,ir transmit 26 1; roku: 13;

Off Trigger:
    {empty}
</pre>
</body>
</html>


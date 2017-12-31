<h1>MQTT Client Plug-in</h1>


<h2>Overview</h2>
The MQTT Client Plug-in provides an client interface to MQTT for HomeVision.
The MQTT interface has three distinct functions:
<ul>
<li>
"External" non-X10 MQTT devices can be controlled and status can be received from them.
Actions such as setting Flags or Variables and running macros can be taken based on that status.
The plug-in PUBLISHES command topics to these devices
and SUBSCRIBES to status topics from these devices.
<li>
X-10 devices defined in HomeVision can be controlled by external entities via MQTT.
The plug-in PUBLISHES status topics from these devices 
and SUBSCRIBES to command topics to these devices.
<li>
<i>Any</i> arbitrary generic MQTT message can be sent from your schedule via serial commands or from NetIO, independent of any configured devices.
</ul>
The client plug-in is designed to work easily with Tasmota based devices, using a similar basic topic and LWT structure.
Other devices that follow different topic structures likely can be accommodated as well.
<h2> Supported MQTT Topics</h2>
<b>Standard and Custom Topics</b>
<br>
<br>
Topics can be assigned to devices either as abbreviated ("Standard") topics or full topics.
Standard topics follow the Tasmota structure, so only the unique sub-topic portion need be entered. Standard topics are indicated by enclosing the sub-topic with "&lt;" and "&gt;".
If a topic starts with a "&lt;", the appropriate prefix is automatically added.
If a topic ends with a "&gt;", the appropriate postfix is automatically added.
<br>
<br>
In fact, if a topic has only a "&lt;" OR a "&gt;", then only the appropriate
prefix OR postfix is automatically added.
Otherwise, the topic is used as-is without any additional portions prepended/appended to it.
Thus by not putting "&lt;" and "&gt;" around your topic,
you can use any topic structure you want.
<br>
<br>
<b>Standard Command Topics</b>
<br>
<br>
The following command topics are supported (using default pre- and post-fixes):
<pre>
        Full Topic     Payload
    cmnd/{topic}/POWER  ON
    cmnd/{topic}/POWER  OFF
    cmnd/{topic}/POWER  TOGGLE
    cmnd/{topic}/POWER  {empty} 
</pre>
{topic} is defined during device configuration.
<br>
The plug-in <i>publishes</i> commands to external devices.
Usually, after receiving one of these commands, an external device will publish its state.
The plug-in receives this report by subscribing to the state topic. (See next.)
An empty payload requests the device to publish its state without changing the state of the device.
<br>
<br>
HomeVision X-10 devices <i>subscribe</i> to commands so that external entities can control them.
Currently, only ON, OFF and TOGGLE are supported.
<br>
<br>
<b>Standard State Topic</b>
<br>
<br>
For each external device, the plug-in <i>subscribes</i> to a state topic as follows:
<pre>
        Full Topic     
    stat/{topic}/POWER
</pre>
If received, the plug-in looks for a message of "on" or "off" and takes action according to the device's configuration.
<br>
<br>
When an X-10 device changes state, the plug-in will <i>publish</i> a state command to indicate the device's new state.
<br>
<br>
<b>Last Will and Testament Topic</b>
<br>
<br>
For each external device <i>with a standard topic</i>, the plug-in <i>subscribes</i> to
a <i>Last Will and Testament</i> topic as follows:
<pre>
        Full Topic     
    tele/{topic}/LWT
</pre>
If received, the plug-in looks for a message of "online" or "offline".
<br>
<br>
LWT is not supported for X-10 devices.
<h2>Configuring Devices</h2>
<b>Ext Devices Tab</b>
<br>
<br>
This tab contains a list of supported external devices.
<ul>
<li>
<i>Device Name</i> is the name of the device for use by serial and NetIO commands.
It must be unique among both external and X-10 device names. It can be the same as the topic, but cannot contain "&lt;", "&gt;", "/" or spaces.
Alphanumeric and the underscore are the only allowed characters.
<i>Device Name</i> cannot be "pub", "sub" or "unsub"; all are reserved keywords for sending generic MQTT messages.
<li>
<i>Topic</i> is the topic used for publishing and subscribing.
See below for Topic rules.
<li>
The <i>Flag/Var</i> column shows the Flag (f#) or Variable (v#) assigned to the device.
If none is assigned, a "-" will show.
<li>
The <i>Macro</i> column shows the Macro(s) assigned to the device in the form {on macro}#/{off macro}#.
If no macro is assigned, a "-" will show. 
<li>
The <i>State</i> column will show "On" or "Off", depending on the reported state of the device.
If the payload was an number, its value, truncated to an integer and masked by 0xFF, will be displayed.
If a variable is assigned, then this is the value that will be written to the variable.
When the state has not (yet) been reported, a "-" will show.
<li>
For each device, its row will be displayed in RED text if the device is reported as "off line" by an LWT message.
However, if an "on Line" LWT or a POWER state messages is received,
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
A "Standard" topic, for which substitution is performed,
is indicated by enclosing it in "&lt;" and "&gt;".
E.g., "<{topic}>".
When such a device is commanded to turn on, it will be "published" by:
<pre>
    cmnd/{topic}/POWER  ON
</pre>
<li>
Topics can contain multiple levels, indicated by "/", but should not start or end with a "/".
<li>
Standard topics should not contain a "#" wildcard, since it must be the last character in a full topic, which isn't possible if substitution is done.
The "#" wildcard is allowed if the topic does not end with a "&gt;".<li>
Standard and custom topics can contain "+" wildcards, once per level.
Examples:
<dl>
<dt>"+"</dt>
<dd>- Matches all topics!</dd>
<dt>"+/a"</dt>
<dd>- Matches all two level topics with "a" as the second level.</dd>
<dt>"a/+"</dt>
<dd>- Matches all two level topics with "a" as the first level.</dd>
<dt>"+/a/+"</dt>
<dd>- Matches all three level topics with "a" as the middle level. </dd>
</dl>
<li>
<i>Device Names</i>, not topics, are used by NetIO and serial commands to publish commands to MQTT devices.
If the "topic" is simple and descriptive, it can be copied to the <i>Name</i> field.
If the "topic" is multi-level, <i>Name</i> must be simpler.
<li>
There is some validation of the <i>Topic</i> and <i>Device Name</i> fields to enforce the above rules and to avoid name duplication, but it may not be perfect.
<li>
For each device, an HV Flag or Variable can be assigned. 
Assigning a Flag or Variable is optional.
There is no checking to make sure a Flag or Variable is not used more than once.
<li>
Macros can be assigned for "On" and "Off" states.
</ul>
<li>
Devices can be edited by clicking the "Edit" button.
This brings up the same window used for adding a new device.
<li>
Use the "Delete" button to delete a device.
When a device is deleted, the Plug-in un-subscribes to any topics related to that device.
<li>
When "Done" is clicked, devices with standard topics are subscribed to their state and LWT full topics.
Devices with custom topics are subscribed only to the topic as-is.
</ul>
<b>Int (X-10) Device Tab</b>
<br>
<br>
This tab contains a list of supported X-10 devices.
<ul>
<li>
<i>ID</i>
is the X-10 device ID.
<li>
<i>Device Name</i> is the name of the device for use by serial and NetIO commands.
It must be unique among both external and X-10 device names. It can be the same as the topic, but cannot contain "&lt;", "&gt;", "/" or spaces.
Alphanumeric and the underscore are the only allowed characters.
<i>Device Name</i> cannot be "pub", "sub" or "unsub"; all are reserved keywords for sending generic MQTT messages.
<li>
<i>Topic</i> is the topic used for publishing and subscribing.
Topic rules are the same as External devices.
<li>
The <i>State</i> column will show "On" or "Off", depending on the reported state of the device.
The auto reporting feature for X-10 devices must be turned on, or you schedule must explicitly send X-10 updates for this to work.
When the state has not (yet) been reported, a "-" will show.
<li>
<i>Level</i> shows the reported X-10 device level.

<li>
Rows can be sorted in ascending or descending order by <i>ID</i>, <i>Device Name</i> or <i>Topic</i> by clicking on the column header. 
</ul>
<i>New/Edit/Delete X-10 Devices</i>
<ul>
<li>
To enter a new device, Click the "New" button and start by selecting the X-10 device.
<ul>
<li>
Clicking "Copy X-10 to Topic, Name" will populate the Topic and Name fields with an appropriate version of the X-10 name.
You can modify these fields to whatever you want, keeping in mind the rules above for topics and device names.
<br>
<br>
More than one X-10 device can have the same topic. This allows a single incoming command to control several X-10 devices.
However, note that if a single topic is assigned to multiple devices, when ANY of those devices changes state, the same status message is published, so that any external client that might be subscribed to the status message won't be able to tell which X-10 device changed state.
Alternatively, if you want to control multiple X-10 devices with a single MQTT command,
a better solution is to set up your topics so you can use the "+" wildcard functionality. Example:
<pre>
Kitchen sink     -> &lt;kitchen/sink&gt;
Kitchen overhead -> &lt;kitchen/overhead&gt;
</pre>
then the incoming MQTT command
<pre>
cmnd/kitchen/+/POWER on
</pre>
would turn on both devices (and any other with the "kitchen/xxx" format.)
Each device would be able to report its state unambiguously.
</ul>
<li>
Devices can be edited by clicking the "Edit" button.
This brings up the same window used for adding a new device.
<li>
Use the "Delete" button to delete a device.
When a device is deleted, the Plug-in un-subscribes to any topics related to that device.<li>
When "Done" is clicked, devices with standard topics are subscribed to their command full topics.
Devices with custom topics are subscribed only to the topic as-is.
</ul>
<b>Settings Tab</b>
<ul>
<li>
Prefixes and Postfixes can be set for "standard" topics.
The defaults conform to the Tasmota structure.
However, they can be changed if necessary.
<li>
"MQTT Broker web/IP Address" defaults to "localhost" which should work if your MQTT broker is on the same computer as HomeVisionXL.
If it doesn't work, or the broker and HomeVisionXL are on different computers,
change it to the MQTT broker's domain or explicit IP address.
<li>
"MQTT Broker Port" defaults to "1883" and probably won't need to change.
<li>
If a username and password is used to log into the broker, check the "Use Username/Password" box and then fill in the username and password.
<li>
"Netio string", "Serial string prefix string", and "Serial string terminator character(s)" are set to reasonable defaults and probably don't need to be changed.
</ul>
<h2>Responding to External Device State Changes</h2>
<b>Flags and Variables</b>
<br>
<br>
If a Flag is assigned to a device, it will be SET when the device reports an "On" state and CLEARed when the device reports an "Off" state.
<br>
<br>
If a Variable is assigned to a device, it will be set to "1" when the device reports an "On" state and set to "0" when the device reports an "Off" state.
<br>
<br>
If the payload contains an integer or floating-point number (instead of "On" or "Off"), the  value is truncated to an integer and is masked with 0x01 for Flags (so even numbers result in "0" or CLEAR and odd numbers result in "1" or SET)
or 0xFF for Variables, making sure the result is within the Variable range of 0-255. Note this Variable masking is essentially a modulo-256 operation; it does not truncate numbers greater than 255 to 255. E.g., a received value of 256 will be converted to 0.
<br>
<br>
<b>Macros</b>
<br>
<br>
Macros can be assigned to the "On" and "Off" states.
The same macro can be assigned to both states, or different macros can be assigned.
You can also assign a macro to just one of the states, leaving the other set to "None".
<br>
<br>
Note that an assigned Flag or Variable is always updated before the macro is run.
<h2>Controlling Devices</h2>
<b>Device Display Area</b>
<br>
<br>
Right-clicking on a Device line in the Device Display Area
will bring up a menu from which you can select "On", "Off", "Toggle" or "State".
When selected, the corresponding command topic is published. (See <i>Command Topics</i> above).
This presumably will make its way through the MQTT broker to the external device which would then act on the command.
<br>
<br>
When selecting a right-click command on an X-10 device, 
the corresponding command topic is published in the same manner as external devices.
No action is taken directly on the X-10 device.
However, since the X-10 device has <i>subscribed</i> to the command topic,
the MQTT broker will send it back to the Plug-in,
which will then set the X-10 device to the requested state.
If the command topic causes a X-10 state change, then the Plug-in completes the sequence by publishing a state topic showing the new state.
Here's a sequence chart example that might make it more clear:
<pre>    HomeVision              Plug-in                   MQTT Broker
                       Select device "Den"
                        and click "Toggle"                   
                       cmnd/den/POWER TOGGLE ---&gt;
                                             &lt;--- cmnd/den/POWER TOGGLE
                   &lt;--- HV cmd to toggle Den
    sends x-10 cmd
     to toggle Den    
    Auto reports
     X-10 state     ---&gt;
                       stat/den/POWER ON     ---&gt;
</pre>
<br>
<br>
<b>Serial Control</b>
<br>
<br>
MQTT devices can be controlled within a schedule via serial commands and take the form:
<pre>
    mqtt: {device name} {command};
</pre>
For example, to toggle a device <i>named</i> "sonoff1",
a serial command would be set to:
<pre>
    mqtt: sonoff1 toggle;
</pre>
"mqtt:" is whatever the "Serial string prefix" is defined as.
":' is whatever the "Serial string terminator character(s)" is defined as.
Besides "toggle" or "2", "on" or "1", "off" or "0", and "state" are allowed.
<br>
<br>
The device <i>name</i> is case-insensitive when matching a device <i>name</i> in the Device list.
The <i>command</i> portion is converted to lower case before being sent.<br>
<br>
Note: Device <i>names</i> are limited to alphas, numbers and the underscore.
<br><br>Note: While serial commands from the schedule work for X-10 devices as well as external devices, it makes more sense to just set the X-10 device directly in the schedule.
In either case, the Plug-in will publish a state change topic if the state actually changed.
<br>
<br>
<b>NetIO</b>
<br>
<br>
MQTT devices can be controlled via NetIO using a "netioaction" command in the NetIO application.
For example, to have a button set up to toggle a device <i>named</i> "sonoff1",
the button's <i>sends</i> attribute would be set to:
<pre>
    sends:  netioaction mqtt sonoff1 toggle
</pre>
"mqtt" is whatever the "Netio string" is defined as.
Besides "toggle" or "2", "on" or "1", "off" or "0", and "state" are allowed.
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
The <i>get</i> command will return either "On" or "Off", depending on the state of the device.
<br>
<br>
Note: This is a "convenience" command, since it actually just reads the state of the Flag or Variable associated with an external device,
or the state of an X-10 device.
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
<br>
<br>
<b>Sending Generic MQTT Messages</b>
<br>
<br>
In addition to the External and X-10 device specific MQTT messages,
the Plug-in allows generic MQTT messages that may or may not be related to any configured device.
This gives freedom to send anything necessary without tying messages to specific configured devices.
Generic messages can be sent by either NetIO or serial commands.
<br>
<br>
Generic MQTT messages can be sent within a schedule via serial commands and take the form:
<pre>
    mqtt: pub {topic} {payload};
    mqtt: sub|unsub {topic};
</pre>
Examples:
<pre>
    mqtt: sub tele/somedevice/state;
    mqtt: unsub tele/somedevice/state;
    mqtt: pub "cmnd/living room/POWER" some payload info
</pre>
Note: If a topic has spaces, the entire topic should be enclosed in double-quotes or braces {}.
<br>
Note: Double-quotes or braces are NOT necessary for any subsequent spaces in the payload portion.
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
</pre>
Note: For NetIO, a topic with spaces must be enclosed by braces {}.
Double-quotes are not allowed due to the way NetIO handles arguments of the netioaction command.


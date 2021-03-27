<!-- $Revision: 1.2 $ -->
<!-- $Date: 2021/03/27 20:35:38 $ -->
<!-- -->
<html>
<body>

<br>
<br>
<h1>Built-in Method</h1>
The MQTT plug-in supports a User Interface for Discovery.
Because this is a feature that most users won't need, and for those who do use it, it is likely a one-time or seldom used feature, it is accessed by a normally "hidden" tab.
To activate the Discovery feature, open the MQTT configuration screen, hover your mouse anywhere on the screen, then press F4. You should see a new "Discovery" tab appear. Alternately pressing F4 will cause the Discovery tab to appear/disappear.
<h2>Using the Built-in Method</h2>
<ul>
<li>
Select "Object Type". Select "All" to discover all objects (those that are in the "Int Objects" list, NOT all of your HomeVisionXL defined objects!)
The "Choose Object(s)" list is NOT populated if you select "All" here.
<li>
If you selected an object type and want to further limit discovery to a subset of those objects, click on each one you want (ctrl-click for selecting more than one.) Otherwise, select "All". If you click on "All" AND also select other objects, only the selected objects will be discovered, not "All".
<li>
Select the discovery type: "Test", "Discover", UnDiscover".
<li>
Check "NO ID in Name?" to not include the object ID in the entity name. Same as the "-noid" option in the manual method.
<li>
Check "Underscore to space in Name?" to replace underscores with spaces in the entity name. Same as the "-nous" option in the manual method.
<li>
Check "Retain Flag for HA published msgs?" to have Home Assistant set the retain flag for "command_topic" messages it sends. Same as the "-retain" option in the manual method.
<li>
Check "Exclude from Device?" to NOT include the object's entity in Home Assistant in an object type device.
Same as the "-nodevice" option in the manual method.
<li>
Click "Run" when all selections are complete. If you have the debug plug-in running, you will see messages for each object selected. This is particularly useful when "Test" is selected.
</ul>
Discovery tab visibility as well as the selection of settings on the Discovery screen are **volatile**; they are not saved when the plug-in is shut down, unlike other plug-in settings.
<h1>Manual Method</h1>
The MQTT Plug-in contains a public procedure to do discovery:
<pre>
    hvObjectDiscovery {-noid} {-nous} {-nodevice} {-retain} <i>add</i> {<i>object_type</i> {<i>id1 id2 ...</i>}}
</pre>
<ul>
<li>
<i>-noid</i> is optional. If present, don't include the object ID (i.e.: A-10) at the beginning of the entity name. Default: include the id. The object ID is still used in <i>unique_id</i> and other identifiers to ensure unique entries there.
<li>
<i>-nous</i> is optional. If present, replace underscores with spaces in the entity name. Default: include any underscores as-is.
<li>
<i>-nodevice</i> is optional. If present, the object's entity in Home Assistant will NOT be included in an object type device. Default: Entity is included.
<li>
<i>-retain</i> is optional. If present, Home Assistant will publish command_topic messages with the retain flag set. Default: retain flag is not set.
<li>
<i>add</i> is required:
 <br>
 1 - for discovery,
 <br>
 0 - for object removal (sends a message asking for the object to be removed from the entity list.)
 <br>
 Any other number results in creating the message(s) and just displaying them in the debug plug-in, but NOT publishing.
 Good for testing that the procedure generates what you expect without actually sending anything.
<li>
If <i>object_type</i> is not present, then it will discover (or remove) all objects (those that are in the "Int Objects" list, NOT all of your defined objects!). If you want to limit discovery or removal to one object type, put that type here. Valid built-in object_types are x10, light, var, flag, flag_b, input, output, analog, temp, ir, hvac.
Also works for other plug-ins that have discoverable devices and provide the proper interface to the Discovery procedures. (Caseta is one such plug-in.)
<li>
If you want to further limit to only certain IDs within a type, list the IDs (the <b><i>numeric form</i></b>, NOT the letter/number form).
</ul>
"flag_b" generates a flag as a <i>binary_sensor</i>. "flag" does a <i>switch</i>.
As a binary_sensor, the flag is "read-only". As a switch, it can be read and written.
You can run discovery on a flag for both types (separately of course). Discovery in this case will generate different <i>unique_IDs</i> and <i>entity IDs</i> for each type. Depending on <i>-noid</i>, names may be the same, but these can be changed in the Home Assistant UI if desired.
There may be a need to have the same flag appear as both (although I don't have a use case for it!)
<br>
<br>
For sensor and binary_sensor objects, if "dc:<i>device_class</i>" is found in the HomeVisionXL Description field of the var, flag (flag_b), input, analog input, or temp (DTS),
a "device_class" attribute will be created with <i>device_class</i> as its value. No validation is made to make sure <i>device_class</i> is a valid "device_class" for the object, and may produce unknown behavior in Home Assistant if invalid.
<br>
<br>
Examples:
<br>
<br>
   Discover all objects:
<pre>
       hvObjectDiscovery 1
</pre>
   Discover some x-10 (a2, B6, C15):
<pre>
       hvObjectDiscovery 1 x10 1 21 46
</pre>
   Show all discovery messages, but don't publish:
<pre>
       hvObjectDiscovery 2
</pre>
   Remove all objects:
<pre>
       hvObjectDiscovery 0
</pre>
   Remove flag 10:
<pre>
       hvObjectDiscovery 0 flag 10
</pre>
   Discover only flag objects (as switches):
<pre>
       hvObjectDiscovery 1 flag
</pre>
   Discover only flag objects (as binary_sensors):
<pre>
       hvObjectDiscovery 1 flag_b
</pre>
   Discover more than one but less than your total object types. No ID or underscores in Name. 
   Add a new command line for each type:
<pre>
      hvObjectDiscovery -noid -nous 1 flag 10
      hvObjectDiscovery -noid -nous 1 x10 1 21 46
</pre>
<h1>Notes</h1>
<ul>
<li>
Entities are created using the object's "Object Name", not its "topic".
<li>
If neither "NO ID in Name?" (or <i>-noid</i>) nor "Underscore to space in Name?" (or <i>-nous</i>) are checked, the entity "name" is constructed from the object's "ID" and "Object Name".
<br>
Example: 
<pre>
    B-12 Garage_Back_Door
</pre>
The entity id will be:
<pre>
    light.b-12_garage_back_door
</pre>
<li>
If "NO ID in Name?" is checked, the entity "name" and id are constructed from the object's "Object Name" only.
<li>
If "Underscore to space in Name?" is checked, underscores are replaced by spaces in the entity "name".
Entity ids always replace spaces in the name with underscores, regardless of this setting.
<br>
Example ("NO ID in Name?"and "Underscore to space in Name?" both selected): 
<pre>
    Garage Back Door
</pre>
The entity id will be:
<pre>
    light.garage_back_door
</pre>
<li>
If "Exclude from Device?" is NOT checked (or -nodevice is not present), for each object type, MQTT Discovery creates a separate "device" that groups all entities created for that type.
Device names will be "HomeVision {Object_type}". 
If "Exclude from Device?" is checked (or -nodevice is present), then the the entity is not included.
<li>
Other plug-ins that support objects that can be discovered (like the caseta plug-in) must create two procedures: a "haObjectDiscovery" procedure that creates calls to the MQTT plug-in's "sendDiscovery" procedure for each object to be discovered, and a "getDiscovDevices" procedure that returns a dict with a list of devices used to populate the "Object Type" and "Choose Objects" lists.
<br>
<br>
Example (as provided by the Caseta Plug-in): 
<pre>
    hvImport sendDiscovery
    hvPublic haObjectDiscovery
    proc haObjectDiscovery {args} {
        ...
        sendDiscovery $noid $nous $retain $nodevice $add $id $name $topic $obj_type $dev_type $model $manuf
        ...
    }
    
    hvPublic getDiscovDevices
    proc getDiscovDevices {} {

        mk::loop row cfg.devices {
            lassign [mk::get $row id name] id name
            dict set caseta caseta $id [list "CA-$id" $name]
        }
        return $caseta
    }
</pre>
If you wish to develop a plug-in that provides discovery, contact the author for details.
</ul>
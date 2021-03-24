<!-- $Revision: 1.1 $ -->
<!-- $Date: 2021/03/15 22:57:28 $ -->
<!-- -->
<html><head>
<link rel="prev" href="index">
<link rel="next" href="HomeVision and Home Assistant">
</head>
<body>

<h1>Built-in Method</h1>
The MQTT plug-in supports a User Interface for Discovery.
Because this is a feature that most users won't need, and for those who do use it, it is likely a one-time or seldom used feature, it is accessed by a normally "hidden" tab.
To activate the Discovery feature, open the MQTT configuration screen, hover your mouse anywhere on the screen, then press F4. You should see a new "Discovery" tab appear. Alternately pressing F4 will cause the Discovery tab to appear/disappear.
<h2>Using the Built-in Method</h2>
Comments about object types, etc. in the above section also apply here.
<ul>
<li>
Select "Object Type". Select "All" to discover all objects (those that are in the "Int Objects" list, NOT all of your HomeVisionXL defined objects!)
The "Choose Object(s)" list is NOT populated if you select "All" here.
<li>
If you selected an object type and want to further limit discovery to a subset of those objects, click on each one you want (ctrl-click for selecting more than one.) Otherwise, select "All". If you click on "All" AND also select other objects, only the selected objects will be discovered, not "All".
Note: you can't select specific Caseta objects. All objects will be discovered. 
<li>
Select the discovery type: "Test", "Discover", UnDiscover".
<li>
Check "NO ID in Name?" to not include the object ID in the entity name. Same as the "-noid" option in the manual method.
<li>
Check "Underscore to space in Name?" to replace underscores with spaces in the entity name. Same as the "-nous" option in the manual method.
<li>
Check "Retain Flag for HA published msgs?" to have Home Assistant set the retain flag for "command_topic" messages it sends. Same as the "-retain" option in the manual method.
<li>
Click "Run" when all selections are complete. If you have the Debug plug-in running, you will see messages for each object selected. This is particularly useful when "Test" is selected.
</ul>
Discovery tab visibility as well as the selection of settings on the Discovery screen are **volatile**; they are not saved when the plug-in is shut down, unlike other plug-in settings.
<h1>Manual Method</h1>
The MQTT Plug-in contains a public procedure to do discovery:
<pre>
 hvObjectDiscovery {-noid} {-nous} {-retain} <i>add</i> {<i>object_type</i> {<i>id1 id2 ...</i>}}
</pre>
<ul>
<li>
<i>-noid</i> is optional. If present, don't include the object ID (i.e.: A-10) at the beginning of the entity name. Default: include the id. The object ID is still used in <i>unique_id</i> and other identifiers to ensure unique entries there.
<li>
<i>-nous</i> is optional. If present, replace underscores with spaces in the entity name. Default: include any underscores as-is.
<li>
<i>-retain</i> is optional. If present, Home Assistant will publish command_topic messages with the retain flag set. Default: retain flag is not set.
<li>
<i>add</i> is required:
 1 - for discovery,
 0 - for device removal (sends a message asking for the device to be removed from the entity list.)
 Any other number results in creating the message(s) and just displaying them in Debug, but NOT publishing.
 Good for testing that the procedure generates what you expect without actually sending anything.
</ul>
If <i>object_type</i> is not present, then it will discover (or remove) all objects (those that are in the "Int Objects" list, NOT all of your defined objects!). If you want to limit discovery or removal to one object type, put that type here. Valid object_types are x10, light, var, flag, flag_b, input, output, analog, temp, ir, hvac.
Also works for Caseta switches if you have the Caseta plug-in running. Use "caseta" as the object_type.
<br>
<br>
Note: "flag_b" generates a flag as a <i>binary_sensor</i>. "flag" does a <i>switch</i>. You can run discovery on a flag for both types (separately of course). Discovery in this case will generate different <i>unique_IDs</i> and <i>names</i> for each type. There may be a need to have the same flag appear as both (although I don't have a use case for it!)
<br>
<br>
If you want to further limit to only certain IDs within a type, list the IDs (the **numeric form**, NOT the letter/number form).
<br>
<br>
For sensor and binary_sensor, if "dc:<i>device_class</i>" is found in the HomeVisionXL Description field of the var, flag (flag_b), input, or temp (DTS),
"device_class" attribute will be created with <i>device_class</i> as its value. No validation is made to make sure <i>device_class</i> is a valid "device_class" for the object, and may produce unknown behavior in Home Assistant if invalid.
<br>
<br>
Examples:
<br>
<br>
   Discover all objects:
<pre>
       hvObjectDiscovery 1
</pre>
   Discover all some (a2, B6, C15) x-10:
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
   Add a new line for each type:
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
For each object type, MQTT Discovery creates a separate "device" that groups all entities created for that type.
Device names will be "HomeVision {Object_type}"
<li>
Other plug-ins that support devices that can be discovered (like the caseta plug-in) must create a "haObjectDiscovery" procedure that creates calls to the MQTT plug-in's "sendDiscovery" procedure for each device to be discovered.
<br>
<br>
Example: 
<pre>
    hvImport sendDiscovery
    hvPublic haObjectDiscovery
    proc haObjectDiscovery {args} {
        ...
        sendDiscovery $noid $nous $retain $add $id $name $topic caseta $model Caseta Lutron
        ...
    }
</pre>
</ul>
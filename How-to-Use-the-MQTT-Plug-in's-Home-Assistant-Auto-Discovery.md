# Manual Method
The MQTT Plug-in contains a public procedure to do discovery:
<pre>
   hvObjectDiscovery {-noid} {-nous} <i>add</i> {<i>object_type</i> {<i>id1 id2 ...</i>}}
</pre>

_-noid_ is optional. If present, don't include the object ID (i.e.: A-10) at the beginning of the entity name. Default: include the id. The object ID is still used in <i>unique_id</i> and other identifiers to ensure unique entries there.
<br><br>
_-nous_ is optional. If present, replace underscores with spaces in the entity name. Default: include any underscores as-is.
<br><br>_add_ is required:
 1 - for discovery,
 0 - for device removal (sends a message asking for the device to be removed from the entity list.)
 Any other number results in creating the message(s) and just displaying them in Debug, but NOT publishing.
 Good for testing that the procedure generates what you expect without actually sending anything.

If _object_type_ is not present, then it will discover (or remove) all objects (those that are in the "Int Objects" list, NOT all of your defined objects!). If you want to limit discovery or removal to one object type, put that type here. Valid object_types are x10, light, flag, flag_b, input, output, analog, temp, ir, hvac.
Also works for Caseta switches if you have the Caseta plug-in running. Use "caseta" as the object_type.

Note: "flag_b" generates a flag as a _binary_sensor_. "flag" does a _switch_. You can run discovery on a flag for both types (separately of course). Discovery in this case will generate different _unique_IDs_ and _names_ for each type. There may be a need to have the same flag appear as both (although I don't have a use case for it!)

If you want to further limit to only certain IDs within a type, list the IDs (the **numeric form**, NOT the letter/number form).

For sensor and binary_sensor, if the FIRST WORD in the HomeVisionXL Description field of the flag (flag_b), input, or temp (DTS) matches any of the following, a "device_class" entry will be created:
 battery, battery_charging, cold, connectivity, door,
 garage_door, gas, heat, light, lock, moisture, motion,
 moving, occupancy, opening, plug, power, presence,
 problem, safety, smoke, sound, vibration, window.


Examples:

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
   Remove all on flag:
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
   Discover more than one but less than your total object types.
   Add a new line for each type:
<pre>
      hvObjectDiscovery 1 flag
      hvObjectDiscovery 1 x10
</pre>
# Built-in Method
The MQTT plug-in supports a User Interface for Discovery.
Because this is a feature that most users won't need, and for those who do use it, it is likely a one-time or seldom used feature, it is accessed by a normally "hidden" tab.
To Activate the Discovery feature, open the MQTT configuration screen, hover your mouse anywhere on the screen, then press F4. You should see a new "Discovery" tab appear. Alternately pressing F4 will cause the Discovery tab to appear/disappear.
## Using the Built-in Method
Comments about object types, etc. in the above section also apply here.

* Select "Object Type". Select "All" to discover all objects (those that are in the "Int Objects" list, NOT all of your HomeVisionXL defined objects!)
* If you selected an object type and want to further limit discovery to a subset of those objects, click on each one you want (ctrl-click for selecting more than one.) Otherwise, select "All". If you click on "ALL" AND also select other objects, only the selected objects will be discovered, not "ALL".
Note: you can't select specific Caseta objects. All objects will be discovered. 
* Select the discovery type.
* Check "NO ID in Name?" to not include the object ID in the entity name. Same as the "-noid" option in the manual method.
* Check "Underscore to space in Name?" to replace underscores with spaces in the entity name. Same as the "-nous" option in the manual method.
* Click "Run" when all selections are complete. If you have the Debug plug-in running, you will see messages for each object selected.

Discovery tab visibility as well as the selection of settings on the Discovery screen are **volitile**; they are not saved when the plug-in is shut down, unlike other plug-in settings.

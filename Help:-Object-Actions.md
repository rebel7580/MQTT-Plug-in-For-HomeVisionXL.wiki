<!-- $Revision: 1.1 $ -->
<!-- $Date: 2018/01/22 18:46:11 $ -->
<html>
<head>
<title>
MQTT Object Actions
</title>
</head>
<body>
The following Table describes the Action and MQTT response for Objects when they receive the following command topic and payload.
<pre>
     topic: cmnd/topic/POWER {Payload}
</pre>
<div align=center>
<table border="1" cellspacing="0">
 <tr>
  <th>Object Type</th>
  <th>Payload</th>
  <th>Action</th>
  <th>Response*</th>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER On
  {level in %}|Off</td>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">on</td>
  <td>Set to On</td>
  <td>stat/topic/POWER On
  {level in %}</td>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">on value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER On
  {level in %}</td>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">off</td>
  <td>Set to Off</td>
  <td>stat/topic/POWER Off</td>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">toggle</td>
  <td>Toggle</td>
  <td>stat/topic/POWER On
  {level in %}|Off</td>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER On
  {level in %}</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER On
  {level in %}|Off</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">on</td>
  <td>Set to On</td>
  <td>stat/topic/POWER On
  {level in %}</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">on value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER On
  {level in %}</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">off</td>
  <td>Set to Off</td>
  <td>stat/topic/POWER Off</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">toggle</td>
  <td>Toggle</td>
  <td>stat/topic/POWER On {level in %}|Off</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER On {level in %}</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER Set|Clear</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">on | set</td>
  <td>Set Flag</td>
  <td>stat/topic/POWER Set</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">on value</td>
  <td>Mask value with 0x01, if 1, then Set; if 0, then Clear</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">off | clear</td>
  <td>Clear Flag</td>
  <td>stat/topic/POWER Clear</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">toggle</td>
  <td>Toggle Flag</td>
  <td>stat/topic/POWER Set|Clear</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">value</td>
  <td>Mask value with 0x01, if 1, then Set; if 0, then Clear</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER {value}</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">on </td>
  <td>Set Variable to 1</td>
  <td>stat/topic/POWER 1</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">on value</td>
  <td>Mask integer with 0xFF, Set Variable with result</td>
  <td>stat/topic/POWER {value}</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">off</td>
  <td>Set Variable to 0</td>
  <td>stat/topic/POWER 0</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">toggle</td>
  <td>Mask Variable value with 0x01, if 1, then Set to 0; if 0, then
  Set to 1</td>
  <td>stat/topic/POWER 0|1</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">value</td>
  <td>Mask value with 0xFF, Set
  Variable with result</td>
  <td>stat/topic/POWER {value}</td>
 </tr>
 <tr>
  <td align="center">Input</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER {High State Label | Low State Label}</td>
 </tr>
 <tr>
  <td align="center">Input</td>
  <td align="center">on</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Input</td>
  <td align="center">on value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Input</td>
  <td align="center">off</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Input</td>
  <td align="center">toggle</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Input</td>
  <td align="center">value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Output</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER {High State Label | Low State Label}</td>
 </tr>
 <tr>
  <td align="center">Output</td>
  <td align="center">on</td>
  <td>Set to high</td>
  <td>stat/topic/POWER {High State Label}</td>
 </tr>
 <tr>
  <td align="center">Output</td>
  <td align="center">on value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Output</td>
  <td align="center">off</td>
  <td>Set to low</td>
  <td>stat/topic/POWER {Low State Label}</td>
 </tr>
 <tr>
  <td align="center">Output</td>
  <td align="center">toggle</td>
  <td>Toggle Output</td>
  <td>stat/topic/POWER {High State Label | Low State Label}</td>
 </tr>
 <tr>
  <td align="center">Output</td>
  <td align="center">value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">HVAC</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER Run|Hold Off|Cool|Heat|Auto Auto|ON {temperature} {setpoint}</td>
 </tr>
 <tr>
  <td align="center">HVAC</td>
  <td align="center">on </td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">HVAC</td>
  <td align="center">on value</td>
  <td>Set Setpoint to value (0-99, ignored otherwise)</td>
  <td>stat/topic/POWER Run|Hold Off|Cool|Heat|Auto Auto|ON {temperature} {setpoint}</td>
 </tr>
 <tr>
  <td align="center">HVAC</td>
  <td align="center">off</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">HVAC</td>
  <td align="center">toggle</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">HVAC</td>
  <td align="center">value</td>
  <td>Set Setpoint to value (0-99, ignored otherwise)</td>
  <td>stat/topic/POWER Run|Hold Off|Cool|Heat|Auto Auto|ON
  {temperature} {setpoint}</td>
 </tr>
 <tr>
  <td align="center">DTS</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER {temperature}</td>
 </tr>
 <tr>
  <td align="center">DTS</td>
  <td align="center">on </td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">DTS</td>
  <td align="center">on value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">DTS</td>
  <td align="center">off</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">DTS</td>
  <td align="center">toggle</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">DTS</td>
  <td align="center">value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Analog</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER {value}</td>
 </tr>
 <tr>
  <td align="center">Analog</td>
  <td align="center">on </td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Analog</td>
  <td align="center">on value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Analog</td>
  <td align="center">off</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Analog</td>
  <td align="center">toggle</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Analog</td>
  <td align="center">value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr></table>
</div>
<br>
<br>
* Except for status queries (payload empty or "?"), status responses are sent only if the Action actually changes the object's state.
For example, if an X-10 switch is initially OFF and the plug-in receives a command to turn it ON followed by another identical one to turn it ON again, the status response will be sent only for the first command.
</body>
</html>

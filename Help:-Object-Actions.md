<!-- $Revision: 1.4 $ -->
<!-- $Date: 2020/05/24 00:56:36 $ -->
<html>

<body>
The following Tables describe the Action and MQTT response for Objects when they receive the following command topic and payload.
<pre>
     <b>topic: cmnd/topic/POWER {Payload}</b>
</pre>
<div align=center>
<table border="1" cellspacing="0">
 <tr>
  <th>Object Type</th>
  <th>Payload</th>
  <th>Action</th>
  <th>Response</th>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER ON
  {level in %}|OFF*</td>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">on</td>
  <td>Set to On</td>
  <td>stat/topic/POWER ON
  {level in %}*</td>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">off</td>
  <td>Set to Off</td>
  <td>stat/topic/POWER OFF*</td>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">toggle</td>
  <td>Toggle</td>
  <td>stat/topic/POWER ON
  {level in %}|OFF*</td>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">on value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER ON
  {level in %}*</td>
 </tr>
 <tr>
  <td align="center">X-10</td>
  <td align="center">value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER ON
  {level in %}*</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER ON
  {level in %}|OFF*</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">on</td>
  <td>Set to On</td>
  <td>stat/topic/POWER ON
  {level in %}*</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">off</td>
  <td>Set to Off</td>
  <td>stat/topic/POWER OFF*</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">toggle</td>
  <td>Toggle</td>
  <td>stat/topic/POWER ON {level in %}|OFF*</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER ON {level in %}*</td>
 </tr>
 <tr>
  <td align="center">Custom Light</td>
  <td align="center">on value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER ON
  {level in %}*</td>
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
  <td align="center">on value</td>
  <td>Mask value with 0x01, if 1, then Set; if 0, then Clear</td>
  <td>stat/topic/POWER Set|Clear</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">value</td>
  <td>Mask value with 0x01, if 1, then Set; if 0, then Clear</td>
  <td>stat/topic/POWER Set|Clear</td>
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
  <td align="center">on value</td>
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
  <td align="center">on value</td>
  <td>Not Supported</td>
  <td>-</td>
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
  <td align="center">on value</td>
  <td>Set Setpoint to value (0-99, ignored otherwise)</td>
  <td>stat/topic/POWER Run|Hold Off|Cool|Heat|Auto Auto|ON {temperature} {setpoint}</td>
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
  <td align="center">on value</td>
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
  <td align="center">on value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td align="center">Analog</td>
  <td align="center">value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 </table>
 <br>
 <br>
 <table border="1" cellspacing="0">
 <tr>
  <th>Object Type</th>
  <th>Var as Flag</th>
  <th>Use 2 Vars</th>
  <th>Payload</th>
  <th>Action</th>
  <th>Response*</th>
 </tr>
  <tr>
  <td align="center">Variable</td>
  <td align="center">x</td>
  <td align="center">x</td>
  <td align="center">none or &quot;?&quot;</td>
  <td>None</td>
  <td>stat/topic/POWER {value}</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">x</td>
  <td align="center">x</td>
  <td align="center">on </td>
  <td>Set Variable to 1</td>
  <td>stat/topic/POWER 1</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">x</td>
  <td align="center">x</td>
  <td align="center">off</td>
  <td>Set Variable to 0</td>
  <td>stat/topic/POWER 0</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">x</td>
  <td align="center">x</td>
  <td align="center">toggle</td>
  <td>Mask Variable value with 0x01, if 1, then Set to 0; if 0, then
  Set to 1</td>
  <td>stat/topic/POWER 0|1</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">-</td>
  <td align="center">on value</td>
  <td>Mask value with 0x01. If 1, Set Var to 1. If 0, Set Var to 0</td>
  <td>stat/topic/POWER 0|1</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">-</td>
  <td align="center">value</td>
  <td>Mask value with 0x01. If 1, Set Var to 1. If 0, Set Var to 0</td>
  <td>stat/topic/POWER 0|1</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">-</td>
  <td align="center">{Count text}</td>
  <td>No Action</td>
  <td></td>
 </tr> <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">No</td>
  <td align="center">on value</td>
  <td>Mask value with 0xFF, Set Variable with result</td>
  <td>stat/topic/POWER {value}</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">No</td>
  <td align="center">value</td>
  <td>Mask value with 0xFF, Set
  Variable with result</td>
  <td>stat/topic/POWER {value}</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">No</td>
  <td align="center">{Count text}</td>
  <td>Increment Var</td>
  <td>stat/topic/POWER {value}</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">Yes</td>
  <td align="center">on value</td>
  <td>Mask value with 0xFFFF. Set
  Var with LSB, Set Var+1 with MSB</td>
  <td>stat/topic/POWER {value}</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">Yes</td>
  <td align="center">value</td>
  <td>Mask value with 0xFFFF. Set
  Var with LSB, Set Var+1 with MSB</td>
  <td>stat/topic/POWER {value}</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">Yes</td>
  <td align="center">{Count text}</td>
  <td>Increment Var, Increment Var+1 if Var overflows</td>
  <td>stat/topic/POWER {value}</td>
 </tr>

</table>

</div>
<br>
<br>

<br>

* Stat responses for X10 and Custom Lights will respond with OFF/ON/ON {level} or 0-100, depending on the setting of the Response Option.
<br><br>
Command Payload Notes:
<ul>
<li>cmnd payloads are case-insensitive.
<li>If Payload is a floating point number, it is truncated to an integer first.
<li>A Payload starting with {Count text} can contain additional trailing words (which are ignored).
</ul>



</body>
</html>

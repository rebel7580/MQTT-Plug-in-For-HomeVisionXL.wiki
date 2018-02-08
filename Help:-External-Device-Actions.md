<!-- $Revision: 1.2 $ -->
<!-- $Date: 2018/02/02 04:08:02 $ -->
<html>
<head>
<title>
MQTT External Device Actions
</title>
</head>
<body>
The following Table describes the Action when External Devices send the following state topic and payload.
<pre>
     topic: stat/topic/POWER
</pre>
<div align=center>
<table border="1" cellspacing="0">
 <tr>
  <th>Flag/Var</th>
  <th>Var as Flag</th>
  <th>Use 2 Vars</th>
  <th>Macro</th>
  <th>Payload</th>
  <th>Action</th>
 </tr>
 <tr>
  <td align="center">x</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">x</td>
  <td align="center">None</td>
  <td>No Action</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">-/-</td>
  <td align="center">on</td>
  <td>Set Flag</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">-/-</td>
  <td align="center">off</td>
  <td>Clear Flag</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">Macro A/-</td>
  <td align="center">on</td>
  <td>Set Flag, then Run Macro A</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">Macro A/-</td>
  <td align="center">off</td>
  <td>Clear Flag</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">-/Macro B</td>
  <td align="center">on</td>
  <td>Set Flag</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">-/Macro B</td>
  <td align="center">off</td>
  <td>Clear Flag, then Run Macro B</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">on</td>
  <td>Set Flag, then Run Macro A</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">off</td>
  <td>Clear Flag, then Run Macro B</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">value</td>
  <td>Mask value with 0x01. If
  1, Set Flag, then Run Macro A, if any<br>
    If 0, Clear Flag, then Run Macro B, if any</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">on value</td>
  <td>Mask value with 0x01. If
  1, Set Flag, then Run Macro A, if any<br>
    If 0, Clear Flag, then Run Macro B, if any</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">-</td>
  <td align="center">-</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">cycle</td>
  <td>No Action</td>
 </tr>
<tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">-/-</td>
  <td align="center">on</td>
  <td>Set Var to 1</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">-/-</td>
  <td align="center">off</td>
  <td>Set Var to 0</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">Macro A/-</td>
  <td align="center">on</td>
  <td>Set Var to 1, then Run Macro A</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">Macro A/-</td>
  <td align="center">off</td>
  <td>Set Var to 0</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">-/Macro B</td>
  <td align="center">on</td>
  <td>Set Var to 1</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">-/Macro B</td>
  <td align="center">off</td>
  <td>Set Var to 0, then Run Macro B</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">on</td>
  <td>Set Var to 1, then Run Macro A</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">off</td>
  <td>Set Var to 0, then Run Macro B</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">value</td>
  <td >Mask value with 0x01. If
  1, Set Var to 1, then Run Macro A, if any.<br>
    If 0, Set Var to 0, then Run Macro B, if any</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">on value</td>
  <td >Mask value with 0x01. If
  1, Set Var to 1, then Run Macro A, if any.<br>
    If 0, Set Var to 0, then Run Macro B, if any</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">Yes</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">cycle</td>
  <td>No Action</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">on</td>
  <td>No Action</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">off</td>
  <td>No Action</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">No</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">value</td>
  <td>Mask value with 0xFF. Set
  Var with result, then Run Macro A, if any</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">No</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">on value</td>
  <td>Mask value with 0xFF. Set
  Var with result, then Run Macro A, if any</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">Yes</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">value</td>
  <td>Mask value with 0xFFFF. Set
  Var with LSB, Set Var+1 with MSB, then Run Macro A, if any</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">Yes</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">on value</td>
  <td>Mask value with 0xFFFF. Set
  Var with LSB, Set Var+1 with MSB, then Run Macro A, if any</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">No</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">cycle</td>
  <td>Increment Var, then Run Macro A, if any</td>
 </tr>
 <tr>
  <td align="center">Variable</td>
  <td align="center">No</td>
  <td align="center">Yes</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">cycle</td>
  <td>Increment Var, Increment Var+1 if Var overflows, then Run Macro A, if any</td>
 </tr>
</table>
</div>
<br>
<br>
Payload Note:
<ul>
<li>If Payload is a floating point number, it is converted to an integer first.
<li>A Payload starting with "cycle" can contain additional trailing words (which are ignored).
</ul>

</body>
</html>
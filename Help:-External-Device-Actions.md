<!-- $Revision: 1.1 $ -->
<!-- $Date: 2018/01/22 18:46:10 $ -->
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
  <th>Macro</th>
  <th>Payload</th>
  <th>Action</th>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">x</td>
  <td align="center">-/-</td>
  <td align="center">on</td>
  <td>Set Flag</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">x</td>
  <td align="center">-/-</td>
  <td align="center">off</td>
  <td>Clear Flag</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">x</td>
  <td align="center">Macro A/-</td>
  <td align="center">on</td>
  <td>Set Flag, then Run Macro A</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">x</td>
  <td align="center">Macro A/-</td>
  <td align="center">off</td>
  <td>Clear Flag</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">x</td>
  <td align="center">-/Macro B</td>
  <td align="center">on</td>
  <td>Set Flag</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">x</td>
  <td align="center">-/Macro B</td>
  <td align="center">off</td>
  <td>Clear Flag, then Run Macro B</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">on</td>
  <td>Set Flag, then Run Macro A</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">off</td>
  <td>Clear Flag, then Run Macro B</td>
 </tr>
 <tr>
  <td align="center">Flag</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">integer</td>
  <td>Mask integer with 0x01, if
  one Set Flag, then Run Macro A, if any.<br>
    If zero, Clear Flag<span></span>then Run Macro
  B, if any</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">x</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">integer</td>
  <td >Mask integer with 0xFF, Set
  Var with result. No Macro is Run</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">Yes</td>
  <td align="center">-/-</td>
  <td align="center">on</td>
  <td>Set Var to 1</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">Yes</td>
  <td align="center">-/-</td>
  <td align="center">off</td>
  <td>Set Var to 0</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">Yes</td>
  <td align="center">Macro A/-</td>
  <td align="center">on</td>
  <td>Set Var to 1, then Run Macro A</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">Yes</td>
  <td align="center">Macro A/-</td>
  <td align="center">off</td>
  <td>Set Var to 0</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">Yes</td>
  <td align="center">-/Macro B</td>
  <td align="center">on</td>
  <td>Set Var to 1</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">Yes</td>
  <td align="center">-/Macro B</td>
  <td align="center">off</td>
  <td>Set Var to 0, then Run Macro B</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">Yes</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">on</td>
  <td>Set Var to 1, then Run Macro A</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">Yes</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">off</td>
  <td>Set Var to 0, then Run Macro B</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">Yes</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">cycle</td>
  <td>No Action</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">No</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">on</td>
  <td>No Action</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">No</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">off</td>
  <td>No Action</td>
 </tr>
 <tr>
  <td align="center">Var</td>
  <td align="center">No</td>
  <td align="center">Macro A / Macro B</td>
  <td align="center">cycle</td>
  <td>Increment Var, then Run Macro A</td>
 </tr>
</table>
</div>
</body>
</html>
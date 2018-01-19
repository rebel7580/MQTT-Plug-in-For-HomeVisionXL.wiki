<html>
<body>
The following Table describes the Action and MQTT response for Objects when they receive the listed command topic and payload.
<br>
<br>
<div align=center>
<table>

 <tr>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td>topic:</td>
  <td colspan=2>cmnd/topic/POWER<span> </span></td>
  <td></td>
 </tr>
 <tr>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td>Object Type</td>
  <td>Payload</td>
  <td>Action</td>
  <td>Response*</td>
 </tr>
 <tr>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td>X-10</td>
  <td>none or &quot;?&quot;</td>
  <td>&nbsp;</td>
  <td>stat/topic/POWER<span >  </span>On
  {level in %}|Off</td>
 </tr>
 <tr>
  <td>X-10</td>
  <td>on<span > </span></td>
  <td>Set to On</td>
  <td>stat/topic/POWER<span >  </span>On
  {level in %}</td>
 </tr>
 <tr>
  <td>X-10</td>
  <td>on value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER<span >  </span>On
  {level in %}</td>
 </tr>
 <tr>
  <td>X-10</td>
  <td>off</td>
  <td>Set to Off</td>
  <td>stat/topic/POWER<span > 
  </span>Off</td>
 </tr>
 <tr>
  <td>X-10</td>
  <td>toggle</td>
  <td>Toggle<span > </span></td>
  <td>stat/topic/POWER<span >  </span>On
  {level in %}|Off</td>
 </tr>
 <tr>
  <td>X-10</td>
  <td>value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER<span >  </span>On
  {level in %}</td>
 </tr>
 <tr>
  <td>Custom Light</td>
  <td>none or &quot;?&quot;</td>
  <td></td>
  <td>stat/topic/POWER<span >  </span>On
  {level in %}|Off</td>
 </tr>
 <tr>
  <td>Custom Light</td>
  <td>on<span > </span></td>
  <td>Set to On</td>
  <td>stat/topic/POWER<span >  </span>On
  {level in %}</td>
 </tr>
 <tr>
  <td>Custom Light</td>
  <td>on value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER<span >  </span>On
  {level in %}</td>
 </tr>
 <tr>
  <td>Custom Light</td>
  <td>off</td>
  <td>Set to Off</td>
  <td>stat/topic/POWER<span > 
  </span>Off</td>
 </tr>
 <tr>
  <td>Custom Light</td>
  <td>toggle</td>
  <td>Toggle<span > </span></td>
  <td>stat/topic/POWER<span >  </span>On
  {level in %}|Off</td>
 </tr>
 <tr>
  <td>Custom Light</td>
  <td>value</td>
  <td>Set to On at level {value}%</td>
  <td>stat/topic/POWER<span >  </span>On
  {level in %}</td>
 </tr>
 <tr>
  <td>Flag</td>
  <td>none or &quot;?&quot;</td>
  <td>&nbsp;</td>
  <td>stat/topic/POWER<span > 
  </span>Set|Clear</td>
 </tr>
 <tr>
  <td>Flag</td>
  <td>on | set</td>
  <td>Set Flag</td>
  <td>stat/topic/POWER<span > 
  </span>Set</td>
 </tr>
 <tr>
  <td>Flag</td>
  <td>on value</td>
  <td>Mask value with 0x01, if one then Set, if zero then Clear</td>
  <td>-</td>
 </tr>
 <tr>
  <td>Flag</td>
  <td>off | clear</td>
  <td>Clear Flag</td>
  <td>stat/topic/POWER<span > 
  </span>Clear</td>
 </tr>
 <tr>
  <td>Flag</td>
  <td>toggle</td>
  <td>Toggle Flag</td>
  <td>stat/topic/POWER<span > 
  </span>Set|Clear</td>
 </tr>
 <tr>
  <td>Flag</td>
  <td>value</td>
  <td>Mask value with 0x01, if one then Set, if zero then Clear</td>
  <td>-</td>
 </tr>
 <tr>
  <td>Var</td>
  <td>none or &quot;?&quot;</td>
  <td></td>
  <td>stat/topic/POWER<span > 
  </span>{value}</td>
 </tr>
 <tr>
  <td>Var</td>
  <td>on<span > </span></td>
  <td>Set Var to 1</td>
  <td>stat/topic/POWER<span >  </span>1</td>
 </tr>
 <tr>
  <td>Var</td>
  <td>on value</td>
  <td>Mask integer with 0xFF, Set
  Var with result</td>
  <td>stat/topic/POWER<span > 
  </span>{value}</td>
 </tr>
 <tr>
  <td>Var</td>
  <td>off</td>
  <td>Set Var to 0</td>
  <td>stat/topic/POWER<span >  </span>0</td>
 </tr>
 <tr>
  <td>Var</td>
  <td>toggle</td>
  <td>Mask Var value with 0x01, if one then Set to 0, if 0 then
  Set to 1</td>
  <td>stat/topic/POWER<span > 
  </span>0|1</td>
 </tr>
 <tr>
  <td>Var</td>
  <td>value</td>
  <td>Mask value with 0xFF, Set
  Var with result</td>
  <td>stat/topic/POWER<span > 
  </span>{value}</td>
 </tr>
 <tr>
  <td>hvac</td>
  <td>none or &quot;?&quot;</td>
  <td>&nbsp;</td>
  <td>stat/topic/POWER Run|Hold Off|Cool|Heat|Auto Auto|ON
  {temperature} {setpoint}</td>
 </tr>
 <tr>
  <td>hvac</td>
  <td>on<span > </span></td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td>hvac</td>
  <td>on value</td>
  <td>Set Setpoint to value</td>
  <td>stat/topic/POWER Run|Hold Off|Cool|Heat|Auto Auto|ON
  {temperature} {setpoint}</td>
 </tr>
 <tr>
  <td>hvac</td>
  <td>off</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td>hvac</td>
  <td>toggle</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td>hvac</td>
  <td>value</td>
  <td>Set Setpoint to value</td>
  <td>stat/topic/POWER Run|Hold Off|Cool|Heat|Auto Auto|ON
  {temperature} {setpoint}</td>
 </tr>
 <tr>
  <td>temp</td>
  <td>none or &quot;?&quot;</td>
  <td>&nbsp;</td>
  <td>stat/topic/POWER {temperature}</td>
 </tr>
 <tr>
  <td>temp</td>
  <td>on<span > </span></td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td>temp</td>
  <td>on value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td>temp</td>
  <td>off</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td>temp</td>
  <td>toggle</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
 <tr>
  <td>temp</td>
  <td>value</td>
  <td>Not Supported</td>
  <td>-</td>
 </tr>
</table>

</div>
<br>
<br>
* Except for status queries (payload empty or "?"), status responses are sent only if the Action actually changes the object's state.
</body>

</html>

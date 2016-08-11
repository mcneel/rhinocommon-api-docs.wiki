# Linetype.GetSegment Method 
 

Gets the segment information at a index.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void GetSegment(
	int index,
	out double length,
	out bool isSolid
)
```

**VB**<br />
``` VB
Public Sub GetSegment ( 
	index As Integer,
	<OutAttribute> ByRef length As Double,
	<OutAttribute> ByRef isSolid As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Zero based index of the segment.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The length of the segment in millimeters.</dd><dt>isSolid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If the length is interpreted as a line, true is assigned during the call to this out parameter. 
If the length is interpreted as a space, then false is assigned during the call to this out parameter.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/77c5xay2" target="_blank">IndexOutOfRangeException</a></td><td>If the index is unacceptable.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Linetype">Linetype Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
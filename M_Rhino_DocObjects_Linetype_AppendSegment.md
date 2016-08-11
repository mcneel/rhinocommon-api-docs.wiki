# Linetype.AppendSegment Method 
 

Adds a segment to the pattern.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int AppendSegment(
	double length,
	bool isSolid
)
```

**VB**<br />
``` VB
Public Function AppendSegment ( 
	length As Double,
	isSolid As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The length of the segment to be added.</dd><dt>isSolid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the length is interpreted as a line. If false, then the length is interpreted as a space.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Index of the added segment.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Linetype">Linetype Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
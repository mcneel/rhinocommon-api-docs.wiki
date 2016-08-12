# CachedTextureCoordinates.TryGetAt Method 
 

Use this method to iterate the cached texture coordinate array.

**Namespace:**&nbsp;<a href="N_Rhino_Render">Rhino.Render</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool TryGetAt(
	int index,
	out double u,
	out double v,
	out double w
)
```

**VB**<br />
``` VB
Public Function TryGetAt ( 
	index As Integer,
	<OutAttribute> ByRef u As Double,
	<OutAttribute> ByRef v As Double,
	<OutAttribute> ByRef w As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index for the vertex to fetch.</dd><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Output parameter which will receive the U value.</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Output parameter which will receive the V value.</dd><dt>w</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Output parameter which will receive the W value, this is only meaningful if <a href="P_Rhino_Render_CachedTextureCoordinates_Dim">Dim</a> is 3.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if index is valid; otherwise returns false.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Render_CachedTextureCoordinates">CachedTextureCoordinates Class</a><br /><a href="N_Rhino_Render">Rhino.Render Namespace</a><br />
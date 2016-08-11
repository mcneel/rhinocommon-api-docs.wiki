# Interop.TryCopyToOnArc Method 
 

Attempts to copy the contents of a Rhino.Geometry.Arc to a RMA.OpenNURBS.OnArc.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool TryCopyToOnArc(
	Arc source,
	Object destination
)
```

**VB**<br />
``` VB
Public Shared Function TryCopyToOnArc ( 
	source As Arc,
	destination As Object
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_Rhino_Geometry_Arc">Rhino.Geometry.Arc</a><br />A source arc.</dd><dt>destination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />A destination OnArc.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation succeeded; false otherwise.

## See Also


#### Reference
<a href="T_Rhino_Runtime_Interop">Interop Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
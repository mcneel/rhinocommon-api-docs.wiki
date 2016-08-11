# BrepFace.SetDomain Method 
 

Sets the surface domain of this face.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public override bool SetDomain(
	int direction,
	Interval domain
)
```

**VB**<br />
``` VB
Public Overrides Function SetDomain ( 
	direction As Integer,
	domain As Interval
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>direction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Direction of face to set (0 = U, 1 = V).</dd><dt>domain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Domain to apply.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepFace">BrepFace Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
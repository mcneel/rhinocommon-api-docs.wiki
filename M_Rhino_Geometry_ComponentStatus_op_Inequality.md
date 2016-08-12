# ComponentStatus.Inequality Operator 
 

Determines if two ComponentStatus objects differ.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	ComponentStatus a,
	ComponentStatus b
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	a As ComponentStatus,
	b As ComponentStatus
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_ComponentStatus">Rhino.Geometry.ComponentStatus</a><br />The first ComponentStatus.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_ComponentStatus">Rhino.Geometry.ComponentStatus</a><br />The second ComponentStatus.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if they are in any way different. False otherwise.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_ComponentStatus">ComponentStatus Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
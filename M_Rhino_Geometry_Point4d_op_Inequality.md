# Point4d.Inequality Operator 
 

Determines whether two Point4d have different values.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	Point4d a,
	Point4d b
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	a As Point4d,
	b As Point4d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Point4d">Rhino.Geometry.Point4d</a><br />The first point.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Point4d">Rhino.Geometry.Point4d</a><br />The second point.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the two points differ in any coordinate; false otherwise.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point4d">Point4d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
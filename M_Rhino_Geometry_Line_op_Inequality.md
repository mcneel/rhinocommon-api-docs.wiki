# Line.Inequality Operator 
 

Determines whether two lines have different values.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	Line a,
	Line b
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	a As Line,
	b As Line
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />A line.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />Another line.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if a has any coordinate that distinguishes it from b; otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Line">Line Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
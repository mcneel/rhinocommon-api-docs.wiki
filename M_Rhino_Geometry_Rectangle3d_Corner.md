# Rectangle3d.Corner Method 
 

Gets the corner at the given index.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d Corner(
	int index
)
```

**VB**<br />
``` VB
Public Function Corner ( 
	index As Integer
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of corner, valid values are: 
0 = lower left (min-x, min-y)

1 = lower right (max-x, min-y)

2 = upper right (max-x, max-y)

3 = upper left (min-x, max-y)</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The point at the given corner index.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Rectangle3d">Rectangle3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
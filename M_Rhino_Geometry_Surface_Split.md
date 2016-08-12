# Surface.Split Method 
 

Splits (divides) the surface into two parts at the specified parameter

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Surface[] Split(
	int direction,
	double parameter
)
```

**VB**<br />
``` VB
Public Function Split ( 
	direction As Integer,
	parameter As Double
) As Surface()
```


#### Parameters
&nbsp;<dl><dt>direction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0 = The surface is split vertically. The "west" side is returned as the first surface in the array and the "east" side is returned as the second surface in the array. 1 = The surface is split horizontally. The "south" side is returned as the first surface in the array and the "north" side is returned as the second surfae in the array</dd><dt>parameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />value of constant parameter in interval returned by Domain(direction)</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a>[]<br />Array of two surfaces on success

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
# Polyline.Trim Method 
 

Constructs a polyline out of a parameter subdomain in this curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Polyline Trim(
	Interval domain
)
```

**VB**<br />
``` VB
Public Function Trim ( 
	domain As Interval
) As Polyline
```


#### Parameters
&nbsp;<dl><dt>domain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The subdomain of the polyline. The integer part of the domain parameters indicate the index of the segment.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Polyline">Polyline</a><br />The polyline as defined by the subdomain, or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Polyline">Polyline Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
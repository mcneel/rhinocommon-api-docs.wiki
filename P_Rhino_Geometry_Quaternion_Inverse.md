# Quaternion.Inverse Property 
 

Computes a new inverted quaternion, 
(a/L2, -b/L2, -c/L2, -d/L2),

where L2 = length squared = (a*a + b*b + c*c + d*d).
 This is the multiplicative inverse, i.e., (a,b,c,d)*(a/L2, -b/L2, -c/L2, -d/L2) = (1,0,0,0). If this is the zero quaternion, then the zero quaternion is returned.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Quaternion Inverse { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Inverse As Quaternion
	Get
```


#### Property Value
Type: <a href="T_Rhino_Geometry_Quaternion">Quaternion</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Quaternion">Quaternion Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
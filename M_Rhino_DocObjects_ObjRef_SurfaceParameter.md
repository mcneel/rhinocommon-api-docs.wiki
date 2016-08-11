# ObjRef.SurfaceParameter Method 
 

If the reference geometry is a surface, brep with one face, or surface edge with a selection point, then this gets the surface paramters of the selection point.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Surface SurfaceParameter(
	out double u,
	out double v
)
```

**VB**<br />
``` VB
Public Function SurfaceParameter ( 
	<OutAttribute> ByRef u As Double,
	<OutAttribute> ByRef v As Double
) As Surface
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The U value is assigned to this out parameter during the call.</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The V value is assigned to this out parameter during the call.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />If the selection point was on a surface, then the surface is returned.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ObjRef">ObjRef Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
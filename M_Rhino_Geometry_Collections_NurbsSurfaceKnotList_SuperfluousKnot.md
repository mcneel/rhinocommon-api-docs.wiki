# NurbsSurfaceKnotList.SuperfluousKnot Method 
 

Computes the knots that are superfluous because they are not used in NURBs evaluation. These make it appear so that the first and last surface spans are different from interior spans. 
http://wiki.mcneel.com/developer/onsuperfluousknot


**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double SuperfluousKnot(
	bool start
)
```

**VB**<br />
``` VB
Public Function SuperfluousKnot ( 
	start As Boolean
) As Double
```


#### Parameters
&nbsp;<dl><dt>start</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the query targets the first knot. Otherwise, the last knot.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A component.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_NurbsSurfaceKnotList">NurbsSurfaceKnotList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />
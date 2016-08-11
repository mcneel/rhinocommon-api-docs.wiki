# PickContext.PickFrustumTest Method (Point3d, Double, Double)
 

Utility for picking 3d point

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool PickFrustumTest(
	Point3d point,
	out double depth,
	out double distance
)
```

**VB**<br />
``` VB
Public Function PickFrustumTest ( 
	point As Point3d,
	<OutAttribute> ByRef depth As Double,
	<OutAttribute> ByRef distance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />\[Missing <param name="point"/> documentation for "M:Rhino.Input.Custom.PickContext.PickFrustumTest(Rhino.Geometry.Point3d,System.Double@,System.Double@)"\]</dd><dt>depth</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />depth returned here for point picks. LARGER values are NEARER to the camera. SMALLER values are FARTHER from the camera.</dd><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />planar distance returned here for point picks. SMALLER values are CLOSER to the pick point</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if there is a hit

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_PickContext">PickContext Class</a><br /><a href="Overload_Rhino_Input_Custom_PickContext_PickFrustumTest">PickFrustumTest Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />
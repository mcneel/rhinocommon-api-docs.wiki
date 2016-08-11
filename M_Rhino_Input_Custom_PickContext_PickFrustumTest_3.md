# PickContext.PickFrustumTest Method (Mesh, PickContext.MeshPickStyle, Point3d, Point2d, Point2d, Double, Double, PickContext.MeshHitFlag, Int32)
 

Utility for picking meshes

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool PickFrustumTest(
	Mesh mesh,
	PickContext.MeshPickStyle pickStyle,
	out Point3d hitPoint,
	out Point2d hitSurfaceUV,
	out Point2d hitTextureCoordinate,
	out double depth,
	out double distance,
	out PickContext.MeshHitFlag hitFlag,
	out int hitIndex
)
```

**VB**<br />
``` VB
Public Function PickFrustumTest ( 
	mesh As Mesh,
	pickStyle As PickContext.MeshPickStyle,
	<OutAttribute> ByRef hitPoint As Point3d,
	<OutAttribute> ByRef hitSurfaceUV As Point2d,
	<OutAttribute> ByRef hitTextureCoordinate As Point2d,
	<OutAttribute> ByRef depth As Double,
	<OutAttribute> ByRef distance As Double,
	<OutAttribute> ByRef hitFlag As PickContext.MeshHitFlag,
	<OutAttribute> ByRef hitIndex As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />mesh to test</dd><dt>pickStyle</dt><dd>Type: <a href="T_Rhino_Input_Custom_PickContext_MeshPickStyle">Rhino.Input.Custom.PickContext.MeshPickStyle</a><br />mode used for pick test</dd><dt>hitPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />location returned here for point picks</dd><dt>hitSurfaceUV</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />If the mesh has surface parameters, set to the surface parameters of the hit point</dd><dt>hitTextureCoordinate</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />If the mesh has texture coordinates, set to the texture coordinate of the hit point. Note that the texture coodinates can be set in many different ways and this information is useless unless you know how the texture coordinates are set on this particular mesh.</dd><dt>depth</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />depth returned here for point picks LARGER values are NEARER to the camera. SMALLER values are FARTHER from the camera.</dd><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />planar distance returned here for point picks. SMALLER values are CLOSER to the pick point</dd><dt>hitFlag</dt><dd>Type: <a href="T_Rhino_Input_Custom_PickContext_MeshHitFlag">Rhino.Input.Custom.PickContext.MeshHitFlag</a><br />For point picks, How to interpret the hitIndex (vertex hit, edge hit, or face hit)</dd><dt>hitIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />index of vertex/edge/face that was hit. Use hitFlag to determine what this index corresponds to</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.Input.Custom.PickContext.PickFrustumTest(Rhino.Geometry.Mesh,Rhino.Input.Custom.PickContext.MeshPickStyle,Rhino.Geometry.Point3d@,Rhino.Geometry.Point2d@,Rhino.Geometry.Point2d@,System.Double@,System.Double@,Rhino.Input.Custom.PickContext.MeshHitFlag@,System.Int32@)"\]

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_PickContext">PickContext Class</a><br /><a href="Overload_Rhino_Input_Custom_PickContext_PickFrustumTest">PickFrustumTest Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />
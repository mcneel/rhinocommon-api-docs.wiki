# DisplayPipeline.DrawMeshShaded Method (Mesh, DisplayMaterial, Int32[])
 

Draws the shaded faces of a given mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void DrawMeshShaded(
	Mesh mesh,
	DisplayMaterial material,
	int[] faceIndices
)
```

**VB**<br />
``` VB
Public Sub DrawMeshShaded ( 
	mesh As Mesh,
	material As DisplayMaterial,
	faceIndices As Integer()
)
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />Mesh to draw.</dd><dt>material</dt><dd>Type: <a href="T_Rhino_Display_DisplayMaterial">Rhino.Display.DisplayMaterial</a><br />Material to draw faces with.</dd><dt>faceIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Indices of specific faces to draw</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_DrawMeshShaded">DrawMeshShaded Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />
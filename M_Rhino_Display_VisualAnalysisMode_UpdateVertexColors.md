# VisualAnalysisMode.UpdateVertexColors Method 
 

If Style==falseColor, then this virtual function must be overridden. Rhino calls this function when it is time for to set the false colors on the analysis mesh vertices. For breps, there is one mesh per face. For mesh objects there is a single mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void UpdateVertexColors(
	RhinoObject obj,
	Mesh[] meshes
)
```

**VB**<br />
``` VB
Protected Overridable Sub UpdateVertexColors ( 
	obj As RhinoObject,
	meshes As Mesh()
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />The object for which to update vertex colors.</dd><dt>meshes</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a>[]<br />An array of meshes that should be updated.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_VisualAnalysisMode">VisualAnalysisMode Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />
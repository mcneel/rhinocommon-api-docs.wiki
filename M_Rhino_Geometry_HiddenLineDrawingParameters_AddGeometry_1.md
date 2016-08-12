# HiddenLineDrawingParameters.AddGeometry Method (GeometryBase, Object)
 

Add geometry that should be included in the calculation

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool AddGeometry(
	GeometryBase geometry,
	Object tag
)
```

**VB**<br />
``` VB
Public Function AddGeometry ( 
	geometry As GeometryBase,
	tag As Object
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>geometry</dt><dd>Type: <a href="T_Rhino_Geometry_GeometryBase">Rhino.Geometry.GeometryBase</a><br />Currently only curves, meshes, breps, surfaces, and extrusions are supported</dd><dt>tag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />arbitrary data to be associated with this geometry</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the type of geometry can be added for calculations. Currently only curves, meshes, breps, surfaces and extrusions are supported

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_HiddenLineDrawingParameters">HiddenLineDrawingParameters Class</a><br /><a href="Overload_Rhino_Geometry_HiddenLineDrawingParameters_AddGeometry">AddGeometry Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
# GetObject.CustomGeometryFilter Method 
 

Checks geometry to see if it can be selected. Override to provide fancy filtering.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual bool CustomGeometryFilter(
	RhinoObject rhObject,
	GeometryBase geometry,
	ComponentIndex componentIndex
)
```

**VB**<br />
``` VB
Public Overridable Function CustomGeometryFilter ( 
	rhObject As RhinoObject,
	geometry As GeometryBase,
	componentIndex As ComponentIndex
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>rhObject</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />parent object being considered.</dd><dt>geometry</dt><dd>Type: <a href="T_Rhino_Geometry_GeometryBase">Rhino.Geometry.GeometryBase</a><br />geometry being considered.</dd><dt>componentIndex</dt><dd>Type: <a href="T_Rhino_Geometry_ComponentIndex">Rhino.Geometry.ComponentIndex</a><br />if >= 0, geometry is a proper sub-part of object->Geometry() with componentIndex.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />The default returns true unless you've set a custom geometry filter. If a custom filter has been set, that delegate is called

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetObject">GetObject Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />
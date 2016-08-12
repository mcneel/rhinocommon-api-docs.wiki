# CachedTextureCoordinates.IndexOf Method 
 

Determines the index of a specific point in this collection.

**Namespace:**&nbsp;<a href="N_Rhino_Render">Rhino.Render</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int IndexOf(
	Point3d item
)
```

**VB**<br />
``` VB
Public Function IndexOf ( 
	item As Point3d
) As Integer
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The point (UV or UVW) to locate in this collection.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index of item if found in the list; otherwise, -1.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/3w0148af" target="_blank">IList(T).IndexOf(T)</a><br />

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Render_CachedTextureCoordinates">CachedTextureCoordinates Class</a><br /><a href="N_Rhino_Render">Rhino.Render Namespace</a><br />
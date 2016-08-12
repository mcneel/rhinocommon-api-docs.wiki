# CachedTextureCoordinates.Item Property 
 

Gets the element at the specified index. Never call the set method, it will always throw a NotSupportedException because this list is read-only.

**Namespace:**&nbsp;<a href="N_Rhino_Render">Rhino.Render</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d this[
	int index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As Integer
) As Point3d
	Get
	Set
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index of the element to get.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The element at the specified index.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ewthkb10" target="_blank">IList(T).Item(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>IList implementation, this list is always read-only so calling the set method will always cause a NotSupportedException to be thrown.</td></tr></table>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Render_CachedTextureCoordinates">CachedTextureCoordinates Class</a><br /><a href="N_Rhino_Render">Rhino.Render Namespace</a><br />
# Surface.Reverse Method (Int32, Boolean)
 

Same as Reverse, but if inPlace is set to true this Surface is modified instead of a new copy being created.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Surface Reverse(
	int direction,
	bool inPlace
)
```

**VB**<br />
``` VB
Public Function Reverse ( 
	direction As Integer,
	inPlace As Boolean
) As Surface
```


#### Parameters
&nbsp;<dl><dt>direction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0 for first parameter's domain, 1 for second parameter's domain.</dd><dt>inPlace</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="inPlace"/> documentation for "M:Rhino.Geometry.Surface.Reverse(System.Int32,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />If inPlace is False, a new reversed surface on success. If inPlace is true, this surface instance is returned on success.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_Reverse">Reverse Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
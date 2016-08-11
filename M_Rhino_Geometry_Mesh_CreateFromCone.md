# Mesh.CreateFromCone Method 
 

Constructs a mesh cone

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Mesh CreateFromCone(
	Cone cone,
	int vertical,
	int around
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromCone ( 
	cone As Cone,
	vertical As Integer,
	around As Integer
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>cone</dt><dd>Type: <a href="T_Rhino_Geometry_Cone">Rhino.Geometry.Cone</a><br />\[Missing <param name="cone"/> documentation for "M:Rhino.Geometry.Mesh.CreateFromCone(Rhino.Geometry.Cone,System.Int32,System.Int32)"\]</dd><dt>vertical</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of faces in the top-to-bottom direction</dd><dt>around</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of faces around the cone</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />\[Missing <returns> documentation for "M:Rhino.Geometry.Mesh.CreateFromCone(Rhino.Geometry.Cone,System.Int32,System.Int32)"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Thrown when cone is invalid.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
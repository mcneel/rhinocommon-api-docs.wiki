# Mesh.CreateFromBox Method (IEnumerable(Point3d), Int32, Int32, Int32)
 

Constructs new mesh from 8 corner points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Mesh CreateFromBox(
	IEnumerable<Point3d> corners,
	int xCount,
	int yCount,
	int zCount
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromBox ( 
	corners As IEnumerable(Of Point3d),
	xCount As Integer,
	yCount As Integer,
	zCount As Integer
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>corners</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />8 points defining the box corners arranged as the vN labels indicate. <pre>
v7_____________v6

|\ |\

| \ | \

| \ _____________\

| v4 | v5

| | | |

| | | |

v3--|----------v2 |

\ | \ |

\ | \ |

\| \|

v0_____________v1</pre></dd><dt>xCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of faces in x-direction.</dd><dt>yCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of faces in y-direction.</dd><dt>zCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of faces in z-direction.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new brep, or null on failure.

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new box mesh, on null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_CreateFromBox">CreateFromBox Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
# Brep.CreateFromBox Method (IEnumerable(Point3d))
 

Constructs new brep from 8 corner points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep CreateFromBox(
	IEnumerable<Point3d> corners
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromBox ( 
	corners As IEnumerable(Of Point3d)
) As Brep
```


#### Parameters
&nbsp;<dl><dt>corners</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />8 points defining the box corners arranged as the vN labels indicate. <pre>
v7_______e6____v6

|\ |\

| e7 | e5

| \ ______e4_____\

e11 v4 | v5

| | e10 |

| | | |

v3--|---e2----v2 e9

\ e8 \ |

e3 | e1|

\| \|

v0_____e0______v1</pre></dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A new box brep, on null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreateFromBox">CreateFromBox Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
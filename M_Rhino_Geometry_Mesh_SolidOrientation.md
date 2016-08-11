# Mesh.SolidOrientation Method 
 

Determines orientation of a "solid" mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int SolidOrientation()
```

**VB**<br />
``` VB
Public Function SolidOrientation As Integer
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />
+1 = mesh is solid with outward facing normals.

-1 = mesh is solid with inward facing normals.

0 = mesh is not solid.


## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
# Mesh.Unweld Method 
 

Makes sure that faces sharing an edge and having a difference of normal greater than or equal to angleToleranceRadians have unique vertexes along that edge, adding vertices if necessary.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void Unweld(
	double angleToleranceRadians,
	bool modifyNormals
)
```

**VB**<br />
``` VB
Public Sub Unweld ( 
	angleToleranceRadians As Double,
	modifyNormals As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>angleToleranceRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Angle at which to make unique vertices.</dd><dt>modifyNormals</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines whether new vertex normals will have the same vertex normal as the original (false) or vertex normals made from the corrsponding face normals (true)</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
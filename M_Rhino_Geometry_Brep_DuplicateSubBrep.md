# Brep.DuplicateSubBrep Method 
 

Copy a subset of this Brep into another Brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Brep DuplicateSubBrep(
	IEnumerable<int> faceIndices
)
```

**VB**<br />
``` VB
Public Function DuplicateSubBrep ( 
	faceIndices As IEnumerable(Of Integer)
) As Brep
```


#### Parameters
&nbsp;<dl><dt>faceIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />array of face indices in this brep to copy. (If any values in faceIndices are out of range or if faceIndices contains duplicates, this function will return null.)</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A brep, or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
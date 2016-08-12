# BrepFaceList.SplitKinkyFaces Method (Double, Boolean)
 

Splits any faces with creases into G1 pieces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SplitKinkyFaces(
	double kinkTolerance,
	bool compact
)
```

**VB**<br />
``` VB
Public Function SplitKinkyFaces ( 
	kinkTolerance As Double,
	compact As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>kinkTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance (in radians) to use for crease detection.</dd><dt>compact</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the Brep will be compacted if possible.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Remarks
If you need to detect whether splitting occured, compare the before and after values of Faces.Count

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepFaceList">BrepFaceList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_BrepFaceList_SplitKinkyFaces">SplitKinkyFaces Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />
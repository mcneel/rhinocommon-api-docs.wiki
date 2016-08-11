# Point3dList.ClosestIndex Method 
 

Finds the index of the point that is closest to a test point in this list.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int ClosestIndex(
	Point3d testPoint
)
```

**VB**<br />
``` VB
Public Function ClosestIndex ( 
	testPoint As Point3d
) As Integer
```


#### Parameters
&nbsp;<dl><dt>testPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />point to compare against.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />index of closest point in the list on success. -1 on error.

## See Also


#### Reference
<a href="T_Rhino_Collections_Point3dList">Point3dList Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />
# BezierCurve.GetBoundingBox Method 
 

Boundingbox solver. Gets the world axis aligned boundingbox for the curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BoundingBox GetBoundingBox(
	bool accurate
)
```

**VB**<br />
``` VB
Public Function GetBoundingBox ( 
	accurate As Boolean
) As BoundingBox
```


#### Parameters
&nbsp;<dl><dt>accurate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, a physically accurate boundingbox will be computed. If not, a boundingbox estimate will be computed. For some geometry types there is no difference between the estimate and the accurate boundingbox. Estimated boundingboxes can be computed much (much) faster than accurate (or "tight") bounding boxes. Estimated bounding boxes are always similar to or larger than accurate bounding boxes.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a><br />The boundingbox of the geometry in world coordinates or BoundingBox.Empty if not bounding box could be found.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BezierCurve">BezierCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
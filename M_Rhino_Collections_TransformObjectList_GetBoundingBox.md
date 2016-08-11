# TransformObjectList.GetBoundingBox Method 
 

Gets the bounding box of all of the objects that this list contains.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public BoundingBox GetBoundingBox(
	bool regularObjects,
	bool grips
)
```

**VB**<br />
``` VB
Public Function GetBoundingBox ( 
	regularObjects As Boolean,
	grips As Boolean
) As BoundingBox
```


#### Parameters
&nbsp;<dl><dt>regularObjects</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if any object except grips should be included; otherwise false.</dd><dt>grips</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if grips should be included; otherwise false.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a><br />Unset BoundingBox if this list is empty.

## See Also


#### Reference
<a href="T_Rhino_Collections_TransformObjectList">TransformObjectList Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />
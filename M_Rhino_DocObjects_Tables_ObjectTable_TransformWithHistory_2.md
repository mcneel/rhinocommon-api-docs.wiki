# ObjectTable.TransformWithHistory Method (Guid, Transform)
 

Constructs a new object that is the transformation of the existing object and records history of the transformation if history recording is turned on. If history recording is not enabled, this function will act the same as Transform(objectId, xform, false)

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid TransformWithHistory(
	Guid objectId,
	Transform xform
)
```

**VB**<br />
``` VB
Public Function TransformWithHistory ( 
	objectId As Guid,
	xform As Transform
) As Guid
```


#### Parameters
&nbsp;<dl><dt>objectId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Id of rhino object to transform.</dd><dt>xform</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />transformation to apply.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />Id of the new object that is the transformation of the existing_object. The new object has identical attributes.

## Remarks
If the object is locked or on a locked layer, then it cannot be transformed.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_TransformWithHistory">TransformWithHistory Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
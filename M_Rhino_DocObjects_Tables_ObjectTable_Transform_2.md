# ObjectTable.Transform Method (Guid, Transform, Boolean)
 

Constructs a new object that is the transformation of the existing object and deletes the existing object if deleteOriginal is true.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid Transform(
	Guid objectId,
	Transform xform,
	bool deleteOriginal
)
```

**VB**<br />
``` VB
Public Function Transform ( 
	objectId As Guid,
	xform As Transform,
	deleteOriginal As Boolean
) As Guid
```


#### Parameters
&nbsp;<dl><dt>objectId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Id of rhino object to transform. This object will be deleted if deleteOriginal is true.</dd><dt>xform</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />transformation to apply.</dd><dt>deleteOriginal</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, the original object is deleted if false, the original object is not deleted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />Id of the new object that is the transformation of the existing_object. The new object has identical attributes.

## Remarks
If the object is locked or on a locked layer, then it cannot be transformed.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Transform">Transform Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
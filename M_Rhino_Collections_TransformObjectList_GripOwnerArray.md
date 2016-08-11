# TransformObjectList.GripOwnerArray Method 
 

Gets access to the GripOwner array of the TransformObjectList object.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject[] GripOwnerArray()
```

**VB**<br />
``` VB
Public Function GripOwnerArray As RhinoObject()
```


#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>[]<br />An array of GripOwner, empty if there were no GripOwners.

## Remarks
Count may not necessarily equal count of GripObjects from GripArray().

## See Also


#### Reference
<a href="T_Rhino_Collections_TransformObjectList">TransformObjectList Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />
# Layer.GetPersistentLocking Method 
 

The persistent locking setting is used for layers that can be locked by a "parent" object. A common case is when a layer is a child layer (Layer.ParentI is not nil). In this case, when a parent layer is locked, then child layers are also locked. The persistent locking setting determines what happens when the parent is unlocked again.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetPersistentLocking()
```

**VB**<br />
``` VB
Public Function GetPersistentLocking As Boolean
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.DocObjects.Layer.GetPersistentLocking"\]

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Layer">Layer Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
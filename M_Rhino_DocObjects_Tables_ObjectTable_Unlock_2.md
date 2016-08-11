# ObjectTable.Unlock Method (Guid, Boolean)
 

If Object().IsLocked() is true, then the object will be returned to normal (visible and selectable) mode.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Unlock(
	Guid objectId,
	bool ignoreLayerMode
)
```

**VB**<br />
``` VB
Public Function Unlock ( 
	objectId As Guid,
	ignoreLayerMode As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>objectId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Id of locked object to unlock.</dd><dt>ignoreLayerMode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, the object will be unlocked even if it is on a layer that is locked or off.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the object was successfully unlocked.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Unlock">Unlock Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
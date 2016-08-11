# LinetypeTable.CurrentLinetype Property 
 

Returns reference to the current linetype. Note that this reference may become invalid after a call to AddLinetype().

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Linetype CurrentLinetype { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property CurrentLinetype As Linetype
	Get
```


#### Property Value
Type: <a href="T_Rhino_DocObjects_Linetype">Linetype</a>

## Remarks
At all times, there is a "current" linetype. Unless otherwise specified, new objects are assigned to the current linetype. The current linetype is never deleted.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
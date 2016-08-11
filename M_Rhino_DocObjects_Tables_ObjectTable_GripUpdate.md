# ObjectTable.GripUpdate Method 
 

Altered grip positions on a RhinoObject are used to calculate an updated object that is added to the document.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject GripUpdate(
	RhinoObject obj,
	bool deleteOriginal
)
```

**VB**<br />
``` VB
Public Function GripUpdate ( 
	obj As RhinoObject,
	deleteOriginal As Boolean
) As RhinoObject
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />object with modified grips to update.</dd><dt>deleteOriginal</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, obj is deleted from the document.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a><br />new RhinoObject on success; otherwise null.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
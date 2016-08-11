# ReplayHistoryData.GetRhinoObjRef Method 
 

In ReplayHistory, use GetRhinoObjRef to convert the information in a history record into the ObjRef that has up to date RhinoObject pointers

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public ObjRef GetRhinoObjRef(
	int id
)
```

**VB**<br />
``` VB
Public Function GetRhinoObjRef ( 
	id As Integer
) As ObjRef
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />HistoryRecord value id</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_ObjRef">ObjRef</a><br />ObjRef on success, null if not successful

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ReplayHistoryData">ReplayHistoryData Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
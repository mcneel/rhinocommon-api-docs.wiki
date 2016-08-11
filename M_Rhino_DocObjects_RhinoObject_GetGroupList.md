# RhinoObject.GetGroupList Method 
 

Allocates an array of group indices of length GroupCount. If <a href="P_Rhino_DocObjects_RhinoObject_GroupCount">GroupCount</a> is 0, then this method returns null.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int[] GetGroupList()
```

**VB**<br />
``` VB
Public Function GetGroupList As Integer()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />An array of group indices, or null if <a href="P_Rhino_DocObjects_RhinoObject_GroupCount">GroupCount</a> is 0.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
# NamedConstructionPlaneTable.Find Method 
 

Finds a named construction plane.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Find(
	string name
)
```

**VB**<br />
``` VB
Public Function Find ( 
	name As String
) As Integer
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of construction plane to search for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of the construction plane with the given name. -1 no construction plane found with the given name.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_NamedConstructionPlaneTable">NamedConstructionPlaneTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
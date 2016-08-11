# NamedConstructionPlaneTable.Add Method 
 

Adds named construction plane to document.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Add(
	string name,
	Plane plane
)
```

**VB**<br />
``` VB
Public Function Add ( 
	name As String,
	plane As Plane
) As Integer
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />If name is empty, a unique name is automatically created. If there is already a named onstruction plane with the same name, that construction plane is replaced.</dd><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />The plane value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />0 based index of named construction plane. -1 on failure.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_NamedConstructionPlaneTable">NamedConstructionPlaneTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
# LinetypeTable.LinetypeIndexForObject Method 
 

Returns the effective linetype index to be used to find the linetype definition to draw an object. If an object's linetype source is LinetypeFromObject, the linetype index in the object's attributes is used. If an object's linetype source is LinetypeFromLayer the linetype index from the object's layer is used.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int LinetypeIndexForObject(
	RhinoObject rhinoObject
)
```

**VB**<br />
``` VB
Public Function LinetypeIndexForObject ( 
	rhinoObject As RhinoObject
) As Integer
```


#### Parameters
&nbsp;<dl><dt>rhinoObject</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />The Rhino object to use in the query.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The effective linetype index.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
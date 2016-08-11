# ObjectTable.FindByFilter Method 
 

Same as GetObjectList but converts the result to an array.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject[] FindByFilter(
	ObjectEnumeratorSettings filter
)
```

**VB**<br />
``` VB
Public Function FindByFilter ( 
	filter As ObjectEnumeratorSettings
) As RhinoObject()
```


#### Parameters
&nbsp;<dl><dt>filter</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectEnumeratorSettings">Rhino.DocObjects.ObjectEnumeratorSettings</a><br />The object enumerator filter to customize inclusion requirements.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>[]<br />A Rhino object array. This array can be emptry but not null.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
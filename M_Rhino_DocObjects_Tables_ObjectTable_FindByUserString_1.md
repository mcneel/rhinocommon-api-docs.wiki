# ObjectTable.FindByUserString Method (String, String, Boolean, Boolean, Boolean, ObjectEnumeratorSettings)
 

Finds all objects whose UserString matches the search patterns.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject[] FindByUserString(
	string key,
	string value,
	bool caseSensitive,
	bool searchGeometry,
	bool searchAttributes,
	ObjectEnumeratorSettings filter
)
```

**VB**<br />
``` VB
Public Function FindByUserString ( 
	key As String,
	value As String,
	caseSensitive As Boolean,
	searchGeometry As Boolean,
	searchAttributes As Boolean,
	filter As ObjectEnumeratorSettings
) As RhinoObject()
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Search pattern for UserString keys (supported wildcards are: ? = any single character, * = any sequence of characters).</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Search pattern for UserString values (supported wildcards are: ? = any single character, * = any sequence of characters).</dd><dt>caseSensitive</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, string comparison will be case sensitive.</dd><dt>searchGeometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, UserStrings attached to the geometry of an object will be searched.</dd><dt>searchAttributes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, UserStrings attached to the attributes of an object will be searched.</dd><dt>filter</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectEnumeratorSettings">Rhino.DocObjects.ObjectEnumeratorSettings</a><br />Filter used to restrict the number of objects searched.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>[]<br />An array of all objects whose UserString matches with the search patterns or null when no such objects could be found.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_FindByUserString">FindByUserString Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
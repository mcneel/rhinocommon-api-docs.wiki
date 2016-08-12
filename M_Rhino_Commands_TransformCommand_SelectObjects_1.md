# TransformCommand.SelectObjects Method (String, ObjectType, TransformObjectList)
 

Selects objects within the command.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
protected Result SelectObjects(
	string prompt,
	ObjectType filter,
	TransformObjectList list
)
```

**VB**<br />
``` VB
Protected Function SelectObjects ( 
	prompt As String,
	filter As ObjectType,
	list As TransformObjectList
) As Result
```


#### Parameters
&nbsp;<dl><dt>prompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The selection prompt.</dd><dt>filter</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectType">Rhino.DocObjects.ObjectType</a><br />Geometry filter to limit selection. Use function above if you do not need specific types.</dd><dt>list</dt><dd>Type: <a href="T_Rhino_Collections_TransformObjectList">Rhino.Collections.TransformObjectList</a><br />A list of objects to transform. This is a special list type.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />The operation result.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Commands_TransformCommand">TransformCommand Class</a><br /><a href="Overload_Rhino_Commands_TransformCommand_SelectObjects">SelectObjects Overload</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />
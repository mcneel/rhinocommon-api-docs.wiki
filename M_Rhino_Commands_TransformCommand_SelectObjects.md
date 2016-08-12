# TransformCommand.SelectObjects Method (String, TransformObjectList)
 

Selects objects within the command.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
protected Result SelectObjects(
	string prompt,
	TransformObjectList list
)
```

**VB**<br />
``` VB
Protected Function SelectObjects ( 
	prompt As String,
	list As TransformObjectList
) As Result
```


#### Parameters
&nbsp;<dl><dt>prompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The selection prompt.</dd><dt>list</dt><dd>Type: <a href="T_Rhino_Collections_TransformObjectList">Rhino.Collections.TransformObjectList</a><br />A list of objects to transform. This is a special list type.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />The operation result.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Commands_TransformCommand">TransformCommand Class</a><br /><a href="Overload_Rhino_Commands_TransformCommand_SelectObjects">SelectObjects Overload</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />
# SelCommand.SelFilter Method 
 

Override this virtual function and return true if object should be selected.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
protected abstract bool SelFilter(
	RhinoObject rhObj
)
```

**VB**<br />
``` VB
Protected MustOverride Function SelFilter ( 
	rhObj As RhinoObject
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>rhObj</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />The object to check regarding selection status.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the object should be selected; false otherwise.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Commands_SelCommand">SelCommand Class</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />
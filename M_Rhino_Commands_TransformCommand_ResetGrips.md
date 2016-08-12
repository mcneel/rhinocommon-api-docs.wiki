# TransformCommand.ResetGrips Method 
 

Sets dynamic grip locations back to starting grip locations. This makes things like the Copy command work when grips are "copied".

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
protected void ResetGrips(
	TransformObjectList list
)
```

**VB**<br />
``` VB
Protected Sub ResetGrips ( 
	list As TransformObjectList
)
```


#### Parameters
&nbsp;<dl><dt>list</dt><dd>Type: <a href="T_Rhino_Collections_TransformObjectList">Rhino.Collections.TransformObjectList</a><br />A list of object to transform. This is a special list type.</dd></dl>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Commands_TransformCommand">TransformCommand Class</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />
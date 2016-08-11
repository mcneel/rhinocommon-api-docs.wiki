# RhinoObject.EnableCustomGrips Method 
 

Turns on/off the object's editing grips.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool EnableCustomGrips(
	CustomObjectGrips customGrips
)
```

**VB**<br />
``` VB
Public Function EnableCustomGrips ( 
	customGrips As CustomObjectGrips
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>customGrips</dt><dd>Type: <a href="T_Rhino_DocObjects_Custom_CustomObjectGrips">Rhino.DocObjects.Custom.CustomObjectGrips</a><br />The custom object grips.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the call succeeded. If you attempt to add custom grips to an object that does not support custom grips, then false is returned.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
# RhinoApp.GetPlugInObject Method (Guid)
 

Gets the object that is returned by PlugIn.GetPlugInObject for a given plug-in. This function attempts to find and load a plug-in with a given Id. When a plug-in is found, it's GetPlugInObject function is called and the result is returned here. Note the plug-in must have already been installed in Rhino or the plug-in manager will not know where to look for a plug-in with a matching id.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Object GetPlugInObject(
	Guid pluginId
)
```

**VB**<br />
``` VB
Public Shared Function GetPlugInObject ( 
	pluginId As Guid
) As Object
```


#### Parameters
&nbsp;<dl><dt>pluginId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Guid for a given plug-in.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />Result of PlugIn.GetPlugInObject for a given plug-in on success.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoApp">RhinoApp Class</a><br /><a href="Overload_Rhino_RhinoApp_GetPlugInObject">GetPlugInObject Overload</a><br /><a href="N_Rhino">Rhino Namespace</a><br />
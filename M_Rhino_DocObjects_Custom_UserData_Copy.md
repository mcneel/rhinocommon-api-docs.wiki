# UserData.Copy Method 
 

Expert user tool that copies user data that has a positive CopyCount from the source object to a destination object. Generally speaking you don't need to use Copy(). Simply rely on things like the copy constructors to do the right thing.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void Copy(
	CommonObject source,
	CommonObject destination
)
```

**VB**<br />
``` VB
Public Shared Sub Copy ( 
	source As CommonObject,
	destination As CommonObject
)
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_Rhino_Runtime_CommonObject">Rhino.Runtime.CommonObject</a><br />A source object for the data.</dd><dt>destination</dt><dd>Type: <a href="T_Rhino_Runtime_CommonObject">Rhino.Runtime.CommonObject</a><br />A destination object for the data.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_UserData">UserData Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />
# UserData.MoveUserDataTo Method 
 

Moves the user data. 
See <a href="M_Rhino_DocObjects_Custom_UserData_MoveUserDataFrom">MoveUserDataFrom(CommonObject)</a> for more information.


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void MoveUserDataTo(
	CommonObject objectToGetUserData,
	Guid id,
	bool append
)
```

**VB**<br />
``` VB
Public Shared Sub MoveUserDataTo ( 
	objectToGetUserData As CommonObject,
	id As Guid,
	append As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>objectToGetUserData</dt><dd>Type: <a href="T_Rhino_Runtime_CommonObject">Rhino.Runtime.CommonObject</a><br />Object data source.</dd><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Target.</dd><dt>append</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If the data should be appended or replaced.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_UserData">UserData Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />
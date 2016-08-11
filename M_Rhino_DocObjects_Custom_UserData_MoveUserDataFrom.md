# UserData.MoveUserDataFrom Method 
 

Moves the user data from objectWithUserData to a temporary data storage identifierd by the return Guid. When MoveUserDataFrom returns, the objectWithUserData will not have any user data.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Guid MoveUserDataFrom(
	CommonObject objectWithUserData
)
```

**VB**<br />
``` VB
Public Shared Function MoveUserDataFrom ( 
	objectWithUserData As CommonObject
) As Guid
```


#### Parameters
&nbsp;<dl><dt>objectWithUserData</dt><dd>Type: <a href="T_Rhino_Runtime_CommonObject">Rhino.Runtime.CommonObject</a><br />Object with user data attached.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />Guid identifier for storage of UserData that is held in a temporary list by this class. This function should be used in conjunction with MoveUserDataTo to transfer the user data to a different object. Returns Guid.Empty if there was no user data to transfer.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_UserData">UserData Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />
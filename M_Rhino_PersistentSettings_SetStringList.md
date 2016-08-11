# PersistentSettings.SetStringList Method 
 

Including a item with the value of StringListRootKey will cause the ProgramData value to get inserted at that location in the list when calling GetStringList.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void SetStringList(
	string key,
	string[] value
)
```

**VB**<br />
``` VB
Public Sub SetStringList ( 
	key As String,
	value As String()
)
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string key.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />An array of values to set.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_PersistentSettings">PersistentSettings Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />
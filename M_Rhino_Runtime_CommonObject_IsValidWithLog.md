# CommonObject.IsValidWithLog Method 
 

Determines if an object is valid. Also provides a report on errors if this object happens not to be valid.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsValidWithLog(
	out string log
)
```

**VB**<br />
``` VB
Public Function IsValidWithLog ( 
	<OutAttribute> ByRef log As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>log</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A textual log. This out parameter is assigned during this call.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if this object is valid; false otherwise.

## See Also


#### Reference
<a href="T_Rhino_Runtime_CommonObject">CommonObject Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
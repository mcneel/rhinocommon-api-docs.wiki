# HostUtils.CheckForRdk Method 
 

Determines if the RDK is loaded.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool CheckForRdk(
	bool throwOnFalse,
	bool usePreviousResult
)
```

**VB**<br />
``` VB
Public Shared Function CheckForRdk ( 
	throwOnFalse As Boolean,
	usePreviousResult As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>throwOnFalse</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if the RDK is not loaded, then throws a <a href="T_Rhino_Runtime_RdkNotLoadedException">RdkNotLoadedException</a>.</dd><dt>usePreviousResult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, then the last result can be used instaed of performing a full check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the RDK is loaded; false if the RDK is not loaded. Note that the <a href="T_Rhino_Runtime_RdkNotLoadedException">RdkNotLoadedException</a> will hinder the retrieval of any return value.

## See Also


#### Reference
<a href="T_Rhino_Runtime_HostUtils">HostUtils Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
# Skin.OnBeginLoadAtStartPlugIns Method 
 

Is called when the first plug-in that loads at start-up is going to be loaded.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void OnBeginLoadAtStartPlugIns(
	int expectedCount
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnBeginLoadAtStartPlugIns ( 
	expectedCount As Integer
)
```


#### Parameters
&nbsp;<dl><dt>expectedCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The complete amount of plug-ins.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Runtime_Skin">Skin Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
# TransformObjectList.AddObjects Method 
 

Add objects to list with a GetObject

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int AddObjects(
	GetObject go,
	bool allowGrips
)
```

**VB**<br />
``` VB
Public Function AddObjects ( 
	go As GetObject,
	allowGrips As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>go</dt><dd>Type: <a href="T_Rhino_Input_Custom_GetObject">Rhino.Input.Custom.GetObject</a><br />Setup the GetObject, ie. prompt, geometry filter, allow pre/post select before passing it as an argument.</dd><dt>allowGrips</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Specifically allow grips to be selected. if true, grips must also be included in geometry filter of the GetObject in order to be selected.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of objects selected.

## See Also


#### Reference
<a href="T_Rhino_Collections_TransformObjectList">TransformObjectList Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />
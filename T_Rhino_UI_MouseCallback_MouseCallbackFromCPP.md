# MouseCallback.MouseCallbackFromCPP Delegate
 

\[Missing <summary> documentation for "T:Rhino.UI.MouseCallback.MouseCallbackFromCPP"\]

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public delegate int MouseCallbackFromCPP(
	IntPtr pRhinoView,
	int which,
	int button,
	int x,
	int y
)
```

**VB**<br />
``` VB
Public Delegate Function MouseCallbackFromCPP ( 
	pRhinoView As IntPtr,
	which As Integer,
	button As Integer,
	x As Integer,
	y As Integer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>pRhinoView</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br /></dd><dt>which</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>button</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="N_Rhino_UI">Rhino.UI Namespace</a><br />
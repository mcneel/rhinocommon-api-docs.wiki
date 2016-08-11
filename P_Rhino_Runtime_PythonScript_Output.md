# PythonScript.Output Property 
 

Gets or sets the Python script "print()" target. 
By default string output goes to the Rhino.RhinoApp.Write function. Set Output if you want to redirect the output from python to a different function while this script executes.


**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Action<string> Output { get; set; }
```

**VB**<br />
``` VB
Public Property Output As Action(Of String)
	Get
	Set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)

## See Also


#### Reference
<a href="T_Rhino_Runtime_PythonScript">PythonScript Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
# HostUtils.ExceptionReportDelegate Delegate
 

Represents a reference to a method that will be called when an exception occurs.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public delegate void ExceptionReportDelegate(
	string source,
	Exception ex
)
```

**VB**<br />
``` VB
Public Delegate Sub ExceptionReportDelegate ( 
	source As String,
	ex As Exception
)
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />An exception source text.</dd><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />An exception.</dd></dl>

## See Also


#### Reference
<a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
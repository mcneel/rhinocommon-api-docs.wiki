# PythonScript.EvaluateExpression Method 
 

Evaluates statements and an expression in the main scripting context.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract Object EvaluateExpression(
	string statements,
	string expression
)
```

**VB**<br />
``` VB
Public MustOverride Function EvaluateExpression ( 
	statements As String,
	expression As String
) As Object
```


#### Parameters
&nbsp;<dl><dt>statements</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />One or several statements.</dd><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />An expression.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The expression result.

## See Also


#### Reference
<a href="T_Rhino_Runtime_PythonScript">PythonScript Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
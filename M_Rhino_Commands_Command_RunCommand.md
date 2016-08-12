# Command.RunCommand Method 
 

Executes the command.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
protected abstract Result RunCommand(
	RhinoDoc doc,
	RunMode mode
)
```

**VB**<br />
``` VB
Protected MustOverride Function RunCommand ( 
	doc As RhinoDoc,
	mode As RunMode
) As Result
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_Rhino_RhinoDoc">Rhino.RhinoDoc</a><br />The current document.</dd><dt>mode</dt><dd>Type: <a href="T_Rhino_Commands_RunMode">Rhino.Commands.RunMode</a><br />The command running mode.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />The command result code.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Commands_Command">Command Class</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />
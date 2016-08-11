# Command.Id Property 
 

Gets the unique ID of this command. It is best to use a Guid attribute for each custom derived command class since this will keep the id consistent between sessions of Rhino <a href="http://msdn2.microsoft.com/en-us/library/3zszt3c4" target="_blank">GuidAttribute</a>

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual Guid Id { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property Id As Guid
	Get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>

## See Also


#### Reference
<a href="T_Rhino_Commands_Command">Command Class</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />
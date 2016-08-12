# Command.ReplayHistory Method 
 

Repeats an operation of a command. 
In order to make this function work, you will likely need to grab the Result property that gives the list of input objects. Then, you will be able to replace these inputs by using one of the UpdateToX() methods of the ReplayHistoryResult.

You should NOT use any document AddX() or ReplaceX() functions, as they will break history.


**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
protected virtual bool ReplayHistory(
	ReplayHistoryData replayData
)
```

**VB**<br />
``` VB
Protected Overridable Function ReplayHistory ( 
	replayData As ReplayHistoryData
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>replayData</dt><dd>Type: <a href="T_Rhino_DocObjects_ReplayHistoryData">Rhino.DocObjects.ReplayHistoryData</a><br />The replay history information.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation succeeded. 
The default implementation always returns false.


## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Commands_Command">Command Class</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />
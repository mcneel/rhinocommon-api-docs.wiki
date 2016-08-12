# ComponentStatus.HasSomeEqualStates Method 
 

For the purposes of this test, Selected and SelectedPersistent are considered equal.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool HasSomeEqualStates(
	ComponentStatus statesFilter,
	ComponentStatus comparand
)
```

**VB**<br />
``` VB
Public Function HasSomeEqualStates ( 
	statesFilter As ComponentStatus,
	comparand As ComponentStatus
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>statesFilter</dt><dd>Type: <a href="T_Rhino_Geometry_ComponentStatus">Rhino.Geometry.ComponentStatus</a><br />If no states are specified, then false is returned.</dd><dt>comparand</dt><dd>Type: <a href="T_Rhino_Geometry_ComponentStatus">Rhino.Geometry.ComponentStatus</a><br />If a state is set in states_filter, the corresponding state in "this" and comparand will be tested.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if at least one tested state in "this" and comparand are identical.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_ComponentStatus">ComponentStatus Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
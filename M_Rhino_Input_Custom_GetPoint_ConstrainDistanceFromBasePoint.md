# GetPoint.ConstrainDistanceFromBasePoint Method 
 

Sets distance constraint from base point.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void ConstrainDistanceFromBasePoint(
	double distance
)
```

**VB**<br />
``` VB
Public Sub ConstrainDistanceFromBasePoint ( 
	distance As Double
)
```


#### Parameters
&nbsp;<dl><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />pass UnsetValue to clear this constraint. Pass 0.0 to disable the ability to set this constraint by typing a number during GetPoint.</dd></dl>

## Remarks
If the base point is set and the distance from base point constraint is > 0, then the picked point is constrained to be this distance from the base point.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />
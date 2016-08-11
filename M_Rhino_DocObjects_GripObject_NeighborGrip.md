# GripObject.NeighborGrip Method 
 

Used to get a grip's logical neighbors, like NURBS curve, suface, and cage control point grips.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public GripObject NeighborGrip(
	int directionR,
	int directionS,
	int directionT,
	bool wrap
)
```

**VB**<br />
``` VB
Public Function NeighborGrip ( 
	directionR As Integer,
	directionS As Integer,
	directionT As Integer,
	wrap As Boolean
) As GripObject
```


#### Parameters
&nbsp;<dl><dt>directionR</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />-1 to go back one grip, +1 to move forward one grip. For curves, surfaces and cages, this is the first parameter direction.</dd><dt>directionS</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />-1 to go back one grip, +1 to move forward one grip. For surfaces and cages this is the second parameter direction.</dd><dt>directionT</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />For cages this is the third parameter direction</dd><dt>wrap</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="wrap"/> documentation for "M:Rhino.DocObjects.GripObject.NeighborGrip(System.Int32,System.Int32,System.Int32,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_GripObject">GripObject</a><br />logical neighbor or null if the is no logical neighbor

## See Also


#### Reference
<a href="T_Rhino_DocObjects_GripObject">GripObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
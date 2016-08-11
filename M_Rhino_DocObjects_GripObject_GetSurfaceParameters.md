# GripObject.GetSurfaceParameters Method 
 

Retrieves the 2d parameter space values of this GripObject from the surface it's associated with.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetSurfaceParameters(
	out double u,
	out double v
)
```

**VB**<br />
``` VB
Public Function GetSurfaceParameters ( 
	<OutAttribute> ByRef u As Double,
	<OutAttribute> ByRef v As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="u"/> documentation for "M:Rhino.DocObjects.GripObject.GetSurfaceParameters(System.Double@,System.Double@)"\]</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="v"/> documentation for "M:Rhino.DocObjects.GripObject.GetSurfaceParameters(System.Double@,System.Double@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True on success. Output is unreliable if return is false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_GripObject">GripObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
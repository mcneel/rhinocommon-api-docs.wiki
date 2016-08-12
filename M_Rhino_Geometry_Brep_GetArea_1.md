# Brep.GetArea Method (Double, Double)
 

Compute the Area of the Brep. If you want proper Area data with moments and error information, use the AreaMassProperties class.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double GetArea(
	double relativeTolerance,
	double absoluteTolerance
)
```

**VB**<br />
``` VB
Public Function GetArea ( 
	relativeTolerance As Double,
	absoluteTolerance As Double
) As Double
```


#### Parameters
&nbsp;<dl><dt>relativeTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Relative tolerance to use for area calculation.</dd><dt>absoluteTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Absolute tolerance to use for area calculation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The area of the Brep.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_GetArea">GetArea Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
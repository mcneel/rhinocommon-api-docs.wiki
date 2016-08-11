# DigitizerPlugIn.PointTolerance Property 
 

The point tolerance is the distance the digitizer must move (in digitizer coordinates) for a new point to be considered real rather than noise. Small desktop digitizer arms have values like 0.001 inches and 0.01 millimeters. This value should never be smaller than the accuracy of the digitizing device.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected abstract double PointTolerance { get; }
```

**VB**<br />
``` VB
Protected MustOverride ReadOnly Property PointTolerance As Double
	Get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_DigitizerPlugIn">DigitizerPlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />
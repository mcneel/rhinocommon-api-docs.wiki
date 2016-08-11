# DigitizerPlugIn.DigitizerUnitSystem Property 
 

Unit system of the points the digitizer passes to SendPoint(). Rhino uses this value when it calibrates a digitizer. This unit system must be not change.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected abstract UnitSystem DigitizerUnitSystem { get; }
```

**VB**<br />
``` VB
Protected MustOverride ReadOnly Property DigitizerUnitSystem As UnitSystem
	Get
```


#### Property Value
Type: <a href="T_Rhino_UnitSystem">UnitSystem</a>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_DigitizerPlugIn">DigitizerPlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />
# PlaneFitResult Enumeration
 

Enumerates all possible outcomes of a Least-Squares plane fitting operation.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum PlaneFitResult
```

**VB**<br />
``` VB
Public Enumeration PlaneFitResult
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.PlaneFitResult.Failure">**Failure**</td><td>-1</td><td>No plane could be found.</td></tr><tr><td /><td target="F:Rhino.Geometry.PlaneFitResult.Success">**Success**</td><td>0</td><td>A plane was successfully fitted.</td></tr><tr><td /><td target="F:Rhino.Geometry.PlaneFitResult.Inconclusive">**Inconclusive**</td><td>1</td><td>A valid plane was found, but it is an inconclusive result. This might happen with co-linear points for example.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
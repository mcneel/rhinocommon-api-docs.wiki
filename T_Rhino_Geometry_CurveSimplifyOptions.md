# CurveSimplifyOptions Enumeration
 

Enumerates the options to use when simplifying a curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum CurveSimplifyOptions
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration CurveSimplifyOptions
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.CurveSimplifyOptions.None">**None**</td><td>0</td><td>No option is specified.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveSimplifyOptions.SplitAtFullyMultipleKnots">**SplitAtFullyMultipleKnots**</td><td>1</td><td>Split NurbsCurves at fully multiple knots. Effectively turning single nurbs segments with kinks into multiple segments.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveSimplifyOptions.RebuildLines">**RebuildLines**</td><td>2</td><td>Replace linear segments with LineCurves.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveSimplifyOptions.RebuildArcs">**RebuildArcs**</td><td>4</td><td>Replace partially circular segments with ArcCurves.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveSimplifyOptions.RebuildRationals">**RebuildRationals**</td><td>8</td><td>Replace rational nurbscurves with constant weights with an equivalent non-rational NurbsCurve.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveSimplifyOptions.AdjustG1">**AdjustG1**</td><td>16</td><td>Adjust Curves at G1-joins.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveSimplifyOptions.Merge">**Merge**</td><td>32</td><td>Merge adjacent co-linear lines or co-circular arcs or combine consecutive line segments into a polyline.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveSimplifyOptions.All">**All**</td><td>63</td><td>Implies all of the simplification functions will be used.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
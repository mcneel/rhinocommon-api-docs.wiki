# NurbsSurfaceKnotList Class
 

Provides access to the knot vector of a nurbs surface.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Collections.NurbsSurfaceKnotList<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public sealed class NurbsSurfaceKnotList : IEnumerable<double>, 
	IEnumerable
```

**VB**<br />
``` VB
Public NotInheritable Class NurbsSurfaceKnotList
	Implements IEnumerable(Of Double), IEnumerable
```

The NurbsSurfaceKnotList type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_NurbsSurfaceKnotList_ClampedAtEnd">ClampedAtEnd</a></td><td>
Determines if a knot vector is clamped.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_NurbsSurfaceKnotList_ClampedAtStart">ClampedAtStart</a></td><td>
Determines if a knot vector is clamped.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_NurbsSurfaceKnotList_Count">Count</a></td><td>
Gets the total number of knots in this curve.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_NurbsSurfaceKnotList_Item">Item</a></td><td>
Gets or sets the knot vector value at the given index.</td></tr></table>&nbsp;
<a href="#nurbssurfaceknotlist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_NurbsSurfaceKnotList_CreatePeriodicKnots">CreatePeriodicKnots</a></td><td>
Compute a clamped, uniform, periodic knot vector based on the current degree and control point count. Does not change values of control vertices.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_NurbsSurfaceKnotList_CreateUniformKnots">CreateUniformKnots</a></td><td>
Compute a clamped, uniform knot vector based on the current degree and control point count. Does not change values of control vertices.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_NurbsSurfaceKnotList_EnsurePrivateCopy">EnsurePrivateCopy</a></td><td>
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_NurbsSurfaceKnotList_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_NurbsSurfaceKnotList_InsertKnot">InsertKnot(Double)</a></td><td>
Inserts a knot and update control point locations. Does not change parameterization or locus of curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_NurbsSurfaceKnotList_InsertKnot_1">InsertKnot(Double, Int32)</a></td><td>
Inserts a knot and update control point locations. Does not change parameterization or locus of curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_NurbsSurfaceKnotList_KnotMultiplicity">KnotMultiplicity</a></td><td>
Get knot multiplicity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_NurbsSurfaceKnotList_RemoveMultipleKnots">RemoveMultipleKnots</a></td><td>
Remove multiple knots from this surface</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_NurbsSurfaceKnotList_SuperfluousKnot">SuperfluousKnot</a></td><td>
Computes the knots that are superfluous because they are not used in NURBs evaluation. These make it appear so that the first and last surface spans are different from interior spans. 
http://wiki.mcneel.com/developer/onsuperfluousknot</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#nurbssurfaceknotlist-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />
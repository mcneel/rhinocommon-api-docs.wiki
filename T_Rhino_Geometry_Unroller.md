# Unroller Class
 

Represents the operation of unrolling a single surface.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Unroller<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class Unroller
```

**VB**<br />
``` VB
Public Class Unroller
```

The Unroller type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller__ctor">Unroller(Brep)</a></td><td>
Initializes a new instance of the Unroller class with a brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller__ctor_1">Unroller(Surface)</a></td><td>
Initializes a new instance of the Unroller class with surface.</td></tr></table>&nbsp;
<a href="#unroller-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Unroller_AbsoluteTolerance">AbsoluteTolerance</a></td><td>
Gets or sets the absolute tolerance for the unrolling operation. 
Absolute tolerance is used in the evaluation of new entities, such as intersections, reprojections and splits.

In the current implementation, absolute tolerance is used in tessellating rails, fitting curves and pulling back trims.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Unroller_ExplodeOutput">ExplodeOutput</a></td><td>
Gets or sets a value determining whether geometry should be exploded.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Unroller_ExplodeSpacing">ExplodeSpacing</a></td><td>
Gets or sets a value determining whether spacing should be exploded.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Unroller_RelativeTolerance">RelativeTolerance</a></td><td>
Gets or sets the relative tolerance for the unrolling operation. 
Relative tolerance is used in the evaluation of intrinsic properties, such as computations "along" the surface or brep.

In the current implementation, relative tolerance is used to decide if a surface is flat enough to try to unroll. That helps ease the scale dependency. The surface has to be linear in one direction within (length * RelativeTolerance) to be considered linear for that purpose. Otherwise smash will ignore that tolerance and unroll anything.</td></tr></table>&nbsp;
<a href="#unroller-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_AddFollowingGeometry">AddFollowingGeometry(Curve)</a></td><td>
Adds a curve that should be unrolled along with the surface/brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_AddFollowingGeometry_5">AddFollowingGeometry(IEnumerable(Curve))</a></td><td>
Adds curves that should be unrolled along with the surface/brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_AddFollowingGeometry_1">AddFollowingGeometry(Point)</a></td><td>
Adds a point that should be unrolled along with the surface/brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_AddFollowingGeometry_2">AddFollowingGeometry(Point3d)</a></td><td>
Adds a point that should be unrolled along with the surface/brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_AddFollowingGeometry_6">AddFollowingGeometry(IEnumerable(Point3d))</a></td><td>
Adds points that should be unrolled along with the surface/brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_AddFollowingGeometry_4">AddFollowingGeometry(TextDot)</a></td><td>
Adds a text dot that should be unrolled along with the surface/brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_AddFollowingGeometry_8">AddFollowingGeometry(IEnumerable(TextDot))</a></td><td>
Adds text dots that should be unrolled along with the surface/brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_AddFollowingGeometry_3">AddFollowingGeometry(Point3d, String)</a></td><td>
Adds a text dot that should be unrolled along with the surface/brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_AddFollowingGeometry_7">AddFollowingGeometry(IEnumerable(Point3d), IEnumerable(String))</a></td><td>
Adds text dots that should be unrolled along with the surface/brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_FollowingGeometryIndex">FollowingGeometryIndex(Curve)</a></td><td>
Given an unrolled curve, returns the index of the source, or following curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_FollowingGeometryIndex_1">FollowingGeometryIndex(TextDot)</a></td><td>
Given an unrolled text dot, returns the index of the source, or following text dot.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_PerformUnroll_1">PerformUnroll(List(Brep))</a></td><td>
Executes unrolling operations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Unroller_PerformUnroll">PerformUnroll(Curve[], Point3d[], TextDot[])</a></td><td>
Executes unrolling operations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#unroller-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
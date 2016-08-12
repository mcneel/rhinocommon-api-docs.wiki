# BezierCurve Class
 

Represents a Bezier curve. 
Note: as an exception, the bezier curve <b>is not</b> derived from <a href="T_Rhino_Geometry_Curve">Curve</a>.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.BezierCurve<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class BezierCurve : IDisposable
```

**VB**<br />
``` VB
Public Class BezierCurve
	Implements IDisposable
```

The BezierCurve type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve__ctor">BezierCurve(IEnumerable(Point2d))</a></td><td>
Create bezier curve with controls defined by a list of 2d points</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve__ctor_1">BezierCurve(IEnumerable(Point3d))</a></td><td>
Create bezier curve with controls defined by a list of 3d points</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve__ctor_2">BezierCurve(IEnumerable(Point4d))</a></td><td>
Create bezier curve with controls defined by a list of 4d points</td></tr></table>&nbsp;
<a href="#beziercurve-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BezierCurve_ControlVertexCount">ControlVertexCount</a></td><td>
Number of control vertices in this curve</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BezierCurve_IsRational">IsRational</a></td><td>
Gets a value indicating whether or not the curve is rational. Rational curves have control-points with custom weights.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BezierCurve_IsValid">IsValid</a></td><td>
Tests an object to see if it is valid.</td></tr></table>&nbsp;
<a href="#beziercurve-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_ChangeDimension">ChangeDimension</a></td><td>
Change dimension of bezier.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_BezierCurve_CreateCubicBeziers">CreateCubicBeziers</a></td><td>
Constructs an array of cubic, non-rational beziers that fit a curve to a tolerance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_BezierCurve_CreateLoftedBezier">CreateLoftedBezier(IEnumerable(Point2d))</a></td><td>
Loft a bezier through a list of points</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_BezierCurve_CreateLoftedBezier_1">CreateLoftedBezier(IEnumerable(Point3d))</a></td><td>
Loft a bezier through a list of points</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_CurvatureAt">CurvatureAt</a></td><td>
Evaluate the curvature vector at a curve parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_BezierCurve_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_BezierCurve_Finalize">Finalize</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_GetBoundingBox">GetBoundingBox</a></td><td>
Boundingbox solver. Gets the world axis aligned boundingbox for the curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_GetControlVertex2d">GetControlVertex2d</a></td><td>
Get location of a control vertex.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_GetControlVertex3d">GetControlVertex3d</a></td><td>
Get location of a control vertex.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_GetControlVertex4d">GetControlVertex4d</a></td><td>
Get location of a control vertex.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_IncreaseDegree">IncreaseDegree</a></td><td>
Increase degree of bezier</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_MakeNonRational">MakeNonRational</a></td><td>
Make bezier non-rational</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_MakeRational">MakeRational</a></td><td>
Make bezier rational</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_PointAt">PointAt</a></td><td>
Evaluates point at a curve parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_TangentAt">TangentAt</a></td><td>
Evaluates the unit tangent vector at a curve parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BezierCurve_ToNurbsCurve">ToNurbsCurve</a></td><td>
Constructs a NURBS curve representation of this curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#beziercurve-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
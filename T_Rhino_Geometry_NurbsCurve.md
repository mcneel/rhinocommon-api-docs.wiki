# NurbsCurve Class
 

Represents a Non Uniform Rational B-Splines (NURBS) curve.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_Runtime_CommonObject">Rhino.Runtime.CommonObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Geometry_GeometryBase">Rhino.Geometry.GeometryBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rhino.Geometry.NurbsCurve<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class NurbsCurve : Curve
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class NurbsCurve
	Inherits Curve
```

The NurbsCurve type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve__ctor">NurbsCurve(NurbsCurve)</a></td><td>
Initializes a NURBS curve by copying its values from another NURBS curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve__ctor_2">NurbsCurve(Int32, Int32)</a></td><td>
Constructs a new Nurbscurve with a specific degree and control-point count.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_NurbsCurve__ctor_3">NurbsCurve(SerializationInfo, StreamingContext)</a></td><td>
Protected constructor for internal use.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_NurbsCurve__ctor_1">NurbsCurve(Int32, Boolean, Int32, Int32)</a></td><td>
Constructs a new NurbsCurve with knot and CV memory allocated.</td></tr></table>&nbsp;
<a href="#nurbscurve-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_Degree">Degree</a></td><td>
Gets the maximum algebraic degree of any span or a good estimate if curve spans are not algebraic.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_Dimension">Dimension</a></td><td>
Gets the dimension of the object. 
The dimension is typically three. For parameter space trimming curves the dimension is two. In rare cases the dimension can be one or greater than three.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_Domain">Domain</a></td><td>
Gets or sets the domain of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_NurbsCurve_HasBezierSpans">HasBezierSpans</a></td><td>
Returns true if the NURBS curve has bezier spans (all distinct knots have multiplitity = degree)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_HasBrepForm">HasBrepForm</a></td><td>
Returns true if the Brep.TryConvertBrep function will be successful for this object
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_HasUserData">HasUserData</a></td><td>
Gets true if this class has any custom information attached to it through UserData.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_IsClosed">IsClosed</a></td><td>
Gets a value indicating whether or not this curve is a closed curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDeformable">IsDeformable</a></td><td>
true if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDocumentControlled">IsDocumentControlled</a></td><td>
If true this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_IsPeriodic">IsPeriodic</a></td><td>
Gets a value indicating whether or not this curve is considered to be Periodic.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_NurbsCurve_IsRational">IsRational</a></td><td>
Gets a value indicating whether or not the curve is rational. Rational curves have control-points with custom weights.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_IsValid">IsValid</a></td><td>
Tests an object to see if it is valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_NurbsCurve_Knots">Knots</a></td><td>
Gets access to the knots (or "knot vector") of this nurbs curve.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_ObjectType">ObjectType</a></td><td>
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_NurbsCurve_Order">Order</a></td><td>
Gets the order of the curve. Order = Degree + 1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_PointAtEnd">PointAtEnd</a></td><td>
Evaluates point at the end of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_PointAtStart">PointAtStart</a></td><td>
Evaluates point at the start of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_NurbsCurve_Points">Points</a></td><td>
Gets access to the control points of this nurbs curve.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_SpanCount">SpanCount</a></td><td>
Gets the number of non-empty smooth (c-infinity) spans in the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_TangentAtEnd">TangentAtEnd</a></td><td>
Evaluate unit tangent vector at the end of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_TangentAtStart">TangentAtStart</a></td><td>
Evaluates the unit tangent vector at the start of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserData">UserData</a></td><td>
List of custom information that is attached to this class.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserDictionary">UserDictionary</a></td><td>
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use sharable set of information.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_UserStringCount">UserStringCount</a></td><td>
Gets the amount of user strings.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr></table>&nbsp;
<a href="#nurbscurve-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ChangeClosedCurveSeam">ChangeClosedCurveSeam</a></td><td>
If this curve is closed, then modify it so that the start/end point is at curve parameter t.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ChangeDimension">ChangeDimension</a></td><td>
Changes the dimension of a curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ClosedCurveOrientation">ClosedCurveOrientation()</a></td><td>
Determines the orientation (counterclockwise or clockwise) of a closed, planar curve in the world xy plane. Only works with simple (no self intersections) closed, planar curves.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ClosedCurveOrientation_1">ClosedCurveOrientation(Plane)</a></td><td>
Determines the orientation (counterclockwise or clockwise) of a closed, planar curve in a given plane. Only works with simple (no self intersections) closed, planar curves.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ClosedCurveOrientation_2">ClosedCurveOrientation(Transform)</a></td><td>
Determines the orientation (counterclockwise or clockwise) of a closed, planar curve. Only works with simple (no self intersections) closed, planar curves.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ClosedCurveOrientation_3">ClosedCurveOrientation(Vector3d)</a></td><td>
Determines the orientation (counterclockwise or clockwise) of a closed, planar curve in a given plane. Only works with simple (no self intersections) closed, planar curves.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ClosestPoint">ClosestPoint(Point3d, Double)</a></td><td>
Finds parameter of the point on a curve that is closest to testPoint. If the maximumDistance parameter is > 0, then only points whose distance to the given point is <= maximumDistance will be returned. Using a positive value of maximumDistance can substantially speed up the search.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ClosestPoint_1">ClosestPoint(Point3d, Double, Double)</a></td><td>
Finds the parameter of the point on a curve that is closest to testPoint. If the maximumDistance parameter is > 0, then only points whose distance to the given point is <= maximumDistance will be returned. Using a positive value of maximumDistance can substantially speed up the search.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ClosestPoints">ClosestPoints(Curve, Point3d, Point3d)</a></td><td>
Gets closest points between this and another curves.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ClosestPoints_1">ClosestPoints(IEnumerable(GeometryBase), Point3d, Point3d, Int32)</a></td><td>
Finds the object (and the closest point in that object) that is closest to this curve. 
<a href="T_Rhino_Geometry_Brep">Breps</a>, <a href="T_Rhino_Geometry_Surface">surfaces</a>, <a href="T_Rhino_Geometry_Curve">curves</a> and <a href="T_Rhino_Geometry_PointCloud">point clouds</a> are examples of objects that can be passed to this function.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ClosestPoints_2">ClosestPoints(IEnumerable(GeometryBase), Point3d, Point3d, Int32, Double)</a></td><td>
Finds the object (and the closest point in that object) that is closest to this curve. 
<a href="T_Rhino_Geometry_Brep">Breps</a>, <a href="T_Rhino_Geometry_Surface">surfaces</a>, <a href="T_Rhino_Geometry_Curve">curves</a> and <a href="T_Rhino_Geometry_PointCloud">point clouds</a> are examples of objects that can be passed to this function.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_ComponentIndex">ComponentIndex</a></td><td>
If this piece of geometry is a component in something larger, like a BrepEdge in a Brep, then this function returns the component index.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_ConstructConstObject">ConstructConstObject</a></td><td>
Assigns a parent object and a subobject index to this.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Contains">Contains(Point3d)</a></td><td>
Computes the relationship between a point and a closed curve region. This curve must be closed or the return value will be Unset. Both curve and point are projected to the World XY plane.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Contains_1">Contains(Point3d, Plane)</a></td><td>
Computes the relationship between a point and a closed curve region. This curve must be closed or the return value will be Unset.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Contains_2">Contains(Point3d, Plane, Double)</a></td><td>
Computes the relationship between a point and a closed curve region. This curve must be closed or the return value will be Unset.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_NurbsCurve_Create">Create</a></td><td>
Constructs a 3D NURBS curve from a list of control points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_NurbsCurve_CreateFromArc">CreateFromArc(Arc)</a></td><td>
Gets a rational degree 2 NURBS curve representation of the arc. Note that the parameterization of NURBS curve does not match arc's transcendental paramaterization.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_NurbsCurve_CreateFromArc_1">CreateFromArc(Arc, Int32, Int32)</a></td><td>
Create a uniform non-ratonal cubic NURBS approximation of an arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_NurbsCurve_CreateFromCircle">CreateFromCircle(Circle)</a></td><td>
Gets a rational degree 2 NURBS curve representation of the circle. Note that the parameterization of NURBS curve does not match circle's transcendental paramaterization. Use GetRadianFromNurbFormParameter() and GetParameterFromRadian() to convert between the NURBS curve parameter and the transcendental parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_NurbsCurve_CreateFromCircle_1">CreateFromCircle(Circle, Int32, Int32)</a></td><td>
Create a uniform non-ratonal cubic NURBS approximation of a circle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_NurbsCurve_CreateFromEllipse">CreateFromEllipse</a></td><td>
Gets a rational degree 2 NURBS curve representation of the ellipse. 
Note that the parameterization of the NURBS curve does not match with the transcendental paramaterization of the ellipsis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_NurbsCurve_CreateFromLine">CreateFromLine</a></td><td>
Gets a non-rational, degree 1 Nurbs curve representation of the line.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_NurbsCurve_CreateSpiral_1">CreateSpiral(Point3d, Vector3d, Point3d, Double, Double, Double, Double)</a></td><td>
Creates a C1 cubic NURBS approximation of a helix or spiral. For a helix, you may have radius0 == radius1. For a spiral radius0 == radius0 produces a circle. Zero and negative radii are permissible.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_NurbsCurve_CreateSpiral">CreateSpiral(Curve, Double, Double, Point3d, Double, Double, Double, Double, Int32)</a></td><td>
Create a C2 non-rational uniform cubic NURBS approximation of a swept helix or spiral.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_CurvatureAt">CurvatureAt</a></td><td>
Evaluate the curvature vector at a curve parameter.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_DerivativeAt">DerivativeAt(Double, Int32)</a></td><td>
Evaluate the derivatives at the specified curve parameter.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_DerivativeAt_1">DerivativeAt(Double, Int32, CurveEvaluationSide)</a></td><td>
Evaluate the derivatives at the specified curve parameter.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_Curve_Dispose">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_DivideAsContour">DivideAsContour</a></td><td>
Divides this curve at fixed steps along a defined contour line.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_DivideByCount">DivideByCount(Int32, Boolean)</a></td><td>
Divide the curve into a number of equal-length segments.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_DivideByCount_1">DivideByCount(Int32, Boolean, Point3d[])</a></td><td>
Divide the curve into a number of equal-length segments.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_DivideByLength">DivideByLength(Double, Boolean)</a></td><td>
Divide the curve into specific length segments.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_DivideByLength_1">DivideByLength(Double, Boolean, Point3d[])</a></td><td>
Divide the curve into specific length segments.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_DivideEquidistant">DivideEquidistant</a></td><td>
Calculates 3d points on a curve where the linear distance between the points is equal.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Duplicate">Duplicate</a></td><td>
Constructs an exact duplicate of this Curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_DuplicateCurve">DuplicateCurve</a></td><td>
Constructs an exact duplicate of this curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_DuplicateSegments">DuplicateSegments</a></td><td>
Polylines will be exploded into line segments. ExplodeCurves will return the curves in topological order.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_DuplicateShallow">DuplicateShallow</a></td><td>
Constructs a light copy of this object. By "light", it is meant that the same underlying data is used until something is done to attempt to change it. For example, you could have a shallow copy of a very heavy mesh object and the same underlying data will be used when doing things like inspecting the number of faces on the mesh. If you modify the location of one of the mesh vertices, the shallow copy will create a full duplicate of the underlying mesh data and the shallow copy will become a deep copy.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_EnsurePrivateCopy">EnsurePrivateCopy</a></td><td>
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Extend_3">Extend(Interval)</a></td><td>
Where possible, analytically extends curve to include the given domain. This will not work on closed curves. The original curve will be identical to the restriction of the resulting curve to the original curve domain.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Extend_4">Extend(Double, Double)</a></td><td>
Where possible, analytically extends curve to include the given domain. This will not work on closed curves. The original curve will be identical to the restriction of the resulting curve to the original curve domain.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Extend">Extend(CurveEnd, CurveExtensionStyle, Point3d)</a></td><td>
Extends a curve to a point.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_Extend_1">Extend(CurveEnd, CurveExtensionStyle, IEnumerable(GeometryBase))</a></td><td>
Extends a curve until it intersects a collection of objects.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Extend_2">Extend(CurveEnd, Double, CurveExtensionStyle)</a></td><td>
Extends a curve by a specific length.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ExtendByArc">ExtendByArc</a></td><td>
Extends a curve by an Arc until it intersects a collection of objects.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ExtendByLine">ExtendByLine</a></td><td>
Extends a curve by a line until it intersects a collection of objects.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ExtendOnSurface">ExtendOnSurface(CurveEnd, BrepFace)</a></td><td>
Extends a curve on a surface.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ExtendOnSurface_1">ExtendOnSurface(CurveEnd, Surface)</a></td><td>
Extends a curve on a surface.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ExtremeParameters">ExtremeParameters</a></td><td>
Returns the parameter values of all local extrema. Parameter values are in increasing order so consecutive extrema define an interval on which each component of the curve is monotone. Note, non-periodic curves always return the end points.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Fair">Fair</a></td><td>
Fairs a curve object. Fair works best on degree 3 (cubic) curves. Attempts to remove large curvature variations while limiting the geometry changes to be no more than the specified tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize()</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_Finalize">Finalize()</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Fit">Fit</a></td><td>
Fits a new curve through an existing curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_FrameAt">FrameAt</a></td><td>
Returns a 3d frame at a parameter.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox_3">GetBoundingBox(Boolean)</a></td><td>
Boundingbox solver. Gets the world axis aligned boundingbox for the geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox">GetBoundingBox(Plane)</a></td><td>
Aligned Boundingbox solver. Gets the plane aligned boundingbox.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox_2">GetBoundingBox(Transform)</a></td><td>
Aligned Boundingbox solver. Gets the world axis aligned boundingbox for the transformed geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox_1">GetBoundingBox(Plane, Box)</a></td><td>
Aligned Boundingbox solver. Gets the plane aligned boundingbox.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_GetConicSectionType">GetConicSectionType()</a></td><td>
Returns the type of conic section based on the curve's shape.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_GetConicSectionType_1">GetConicSectionType(Point3d, Point3d, Point3d)</a></td><td>
Returns the type of conic section based on the curve's shape.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_GetCurveParameterFromNurbsFormParameter">GetCurveParameterFromNurbsFormParameter</a></td><td>
Convert a NURBS curve parameter to a curve parameter.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_GetLength">GetLength()</a></td><td>
Gets the length of the curve with a fractional tolerance of 1.0e-8.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_GetLength_2">GetLength(Double)</a></td><td>
Get the length of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_GetLength_1">GetLength(Interval)</a></td><td>
Get the length of a sub-section of the curve with a fractional tolerance of 1e-8.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_GetLength_3">GetLength(Double, Interval)</a></td><td>
Get the length of a sub-section of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_GetNextDiscontinuity">GetNextDiscontinuity</a></td><td>
Searches for a derivative, tangent, or curvature discontinuity.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_GetNurbsFormParameterFromCurveParameter">GetNurbsFormParameterFromCurveParameter</a></td><td>
Convert a curve parameter to a NURBS curve parameter.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_GetObjectData">GetObjectData</a></td><td>
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_GetPerpendicularFrames">GetPerpendicularFrames</a></td><td>
Gets a collection of perpendicular frames along the curve. Perpendicular frames are also known as 'Zero-twisting frames' and they minimize rotation from one frame to the next.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetUserString">GetUserString</a></td><td>
Gets user string from this geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetUserStrings">GetUserStrings</a></td><td>
Gets a copy of all (user key string, user value string) pairs attached to this geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve_GrevilleParameter">GrevilleParameter</a></td><td>
Gets the greville (edit point) parameter that belongs to the control point at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve_GrevilleParameters">GrevilleParameters</a></td><td>
Gets all Greville (Edit point) parameters for this curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve_GrevillePoint">GrevillePoint</a></td><td>
Gets the greville (edit point) parameter that belongs to the control point at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve_GrevillePoints">GrevillePoints</a></td><td>
Gets all Greville (Edit) points for this curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_HasNurbsForm">HasNurbsForm</a></td><td>
Does a NURBS curve representation of this curve exist?
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_NurbsCurve_IncreaseDegree">IncreaseDegree</a></td><td>
Increase the degree of this curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsArc">IsArc()</a></td><td>
Test a curve to see if it can be represented by an arc or circle within RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsArc_1">IsArc(Double)</a></td><td>
Test a curve to see if it can be represented by an arc or circle within the given tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsCircle">IsCircle()</a></td><td>
Test a curve to see if it can be represented by a circle within RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsCircle_1">IsCircle(Double)</a></td><td>
Test a curve to see if it can be represented by a circle within the given tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsClosable">IsClosable(Double)</a></td><td>
Decide if it makes sense to close off this curve by moving the endpoint to the start based on start-end gap size and length of curve as approximated by chord defined by 6 points.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsClosable_1">IsClosable(Double, Double, Double)</a></td><td>
Decide if it makes sense to close off this curve by moving the endpoint to the start based on start-end gap size and length of curve as approximated by chord defined by 6 points.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsContinuous">IsContinuous</a></td><td>
Test continuity at a curve parameter value.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_NurbsCurve_IsDuplicate">IsDuplicate</a></td><td>
Determines if two curves are similar.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsEllipse">IsEllipse()</a></td><td>
Test a curve to see if it can be represented by an ellipse within RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsEllipse_1">IsEllipse(Double)</a></td><td>
Test a curve to see if it can be represented by an ellipse within a given tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsInPlane">IsInPlane(Plane)</a></td><td>
Test a curve to see if it lies in a specific plane.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsInPlane_1">IsInPlane(Plane, Double)</a></td><td>
Test a curve to see if it lies in a specific plane.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_IsLinear">IsLinear()</a></td><td>
Test a curve to see if it is linear to within RhinoMath.ZeroTolerance units (1e-12).
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsLinear_1">IsLinear(Double)</a></td><td>
Test a curve to see if it is linear to within the custom tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_IsPlanar">IsPlanar()</a></td><td>
Test a curve for planarity.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsPlanar_1">IsPlanar(Double)</a></td><td>
Test a curve for planarity.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_IsPolyline">IsPolyline</a></td><td>
Several types of Curve can have the form of a polyline including a degree 1 NurbsCurve, a PolylineCurve, and a PolyCurve all of whose segments are some form of polyline. IsPolyline tests a curve to see if it can be represented as a polyline.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_IsShort">IsShort(Double)</a></td><td>
Used to quickly find short curves.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_IsShort_1">IsShort(Double, Interval)</a></td><td>
Used to quickly find short curves.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_IsValidWithLog">IsValidWithLog</a></td><td>
Determines if an object is valid. Also provides a report on errors if this object happens not to be valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_LengthParameter">LengthParameter(Double, Double)</a></td><td>
Gets the parameter along the curve which coincides with a given length along the curve. A fractional tolerance of 1e-8 is used in this version of the function.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_LengthParameter_1">LengthParameter(Double, Double, Interval)</a></td><td>
Gets the parameter along the curve which coincides with a given length along the curve. A fractional tolerance of 1e-8 is used in this version of the function.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_LengthParameter_2">LengthParameter(Double, Double, Double)</a></td><td>
Gets the parameter along the curve which coincides with a given length along the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_LengthParameter_3">LengthParameter(Double, Double, Double, Interval)</a></td><td>
Gets the parameter along the curve which coincides with a given length along the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_MakeClosed">MakeClosed</a></td><td>
If IsClosed, just return true. Otherwise, decide if curve can be closed as follows: Linear curves polylinear curves with 2 segments, Nurbs with 3 or less control points cannot be made closed. Also, if tolerance > 0 and the gap between start and end is larger than tolerance, curve cannot be made closed. Adjust the curve's endpoint to match its start point.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_MakeDeformable">MakeDeformable</a></td><td>
If possible, converts the object into a form that can be accurately modified with "squishy" transformations like projections, shears, an non-uniform scaling.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve_MakePiecewiseBezier">MakePiecewiseBezier</a></td><td>
Clamps ends and adds knots so the NURBS curve has bezier spans (all distinct knots have multiplitity = degree).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_MemoryEstimate">MemoryEstimate</a></td><td>
Computes an estimate of the number of bytes that this object is using in memory.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_Curve_NonConstOperation">NonConstOperation</a></td><td>
For derived classes implementers. 
Defines the necessary implementation to free the instance from being const.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_NormalizedLengthParameter">NormalizedLengthParameter(Double, Double)</a></td><td>
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve. A fractional tolerance of 1e-8 is used in this version of the function.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_NormalizedLengthParameter_1">NormalizedLengthParameter(Double, Double, Interval)</a></td><td>
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve. A fractional tolerance of 1e-8 is used in this version of the function.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_NormalizedLengthParameter_2">NormalizedLengthParameter(Double, Double, Double)</a></td><td>
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_NormalizedLengthParameter_3">NormalizedLengthParameter(Double, Double, Double, Interval)</a></td><td>
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_NormalizedLengthParameters">NormalizedLengthParameters(Double[], Double)</a></td><td>
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve. A fractional tolerance of 1e-8 is used in this version of the function.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_NormalizedLengthParameters_1">NormalizedLengthParameters(Double[], Double, Interval)</a></td><td>
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve. A fractional tolerance of 1e-8 is used in this version of the function.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_NormalizedLengthParameters_2">NormalizedLengthParameters(Double[], Double, Double)</a></td><td>
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_NormalizedLengthParameters_3">NormalizedLengthParameters(Double[], Double, Double, Interval)</a></td><td>
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Offset">Offset(Plane, Double, Double, CurveOffsetCornerStyle)</a></td><td>
Offsets this curve. If you have a nice offset, then there will be one entry in the array. If the original curve had kinks or the offset curve had self intersections, you will get multiple segments in the offset_curves[] array.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Offset_1">Offset(Point3d, Vector3d, Double, Double, CurveOffsetCornerStyle)</a></td><td>
Offsets this curve. If you have a nice offset, then there will be one entry in the array. If the original curve had kinks or the offset curve had self intersections, you will get multiple segments in the offset_curves[] array.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_OffsetNormalToSurface">OffsetNormalToSurface</a></td><td>
Finds a curve by offsetting an existing curve normal to a surface. The caller is responsible for ensuring that the curve lies on the input surface.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_OffsetOnSurface">OffsetOnSurface(BrepFace, Point2d, Double)</a></td><td>
Offset a curve on a brep face surface. This curve must lie on the surface. 
This overload allows to specify a surface point at which the offset will pass.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_OffsetOnSurface_1">OffsetOnSurface(BrepFace, Double, Double)</a></td><td>
Offset this curve on a brep face surface. This curve must lie on the surface.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_OffsetOnSurface_3">OffsetOnSurface(Surface, Point2d, Double)</a></td><td>
Offset a curve on a surface. This curve must lie on the surface. 
This overload allows to specify a surface point at which the offset will pass.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_OffsetOnSurface_4">OffsetOnSurface(Surface, Double, Double)</a></td><td>
Offset a curve on a surface. This curve must lie on the surface.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_OffsetOnSurface_2">OffsetOnSurface(BrepFace, Double[], Double[], Double)</a></td><td>
Offset a curve on a brep face surface. This curve must lie on the surface. 
This overload allows to specify different offsets for different curve parameters.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_OffsetOnSurface_5">OffsetOnSurface(Surface, Double[], Double[], Double)</a></td><td>
Offset this curve on a surface. This curve must lie on the surface. 
This overload allows to specify different offsets for different curve parameters.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_GeometryBase_OnSwitchToNonConst">OnSwitchToNonConst</a></td><td>
Is called when a non-const operation occurs.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_PerpendicularFrameAt">PerpendicularFrameAt</a></td><td>
Return a 3d frame at a parameter. This is slightly different than FrameAt in that the frame is computed in a way so there is minimal rotation from one frame to the next.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_PointAt">PointAt</a></td><td>
Evaluates point at a curve parameter.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_PointAtLength">PointAtLength</a></td><td>
Gets a point at a certain length along the curve. The length must be non-negative and less than or equal to the length of the curve. Lengths will not be wrapped when the curve is closed or periodic.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_PointAtNormalizedLength">PointAtNormalizedLength</a></td><td>
Gets a point at a certain normalized length along the curve. The length must be between or including 0.0 and 1.0, where 0.0 equals the start of the curve and 1.0 equals the end of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_PullToBrepFace">PullToBrepFace(BrepFace, Double)</a></td><td>
Pulls this curve to a brep face and returns the result of that operation.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_PullToMesh">PullToMesh</a></td><td>
Makes a polyline approximation of the curve and gets the closest point on the mesh for each point on the curve. Then it "connects the points" so that you have a polyline on the mesh.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Rebuild">Rebuild</a></td><td>
Rebuild a curve with a specific point count.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_RemoveShortSegments">RemoveShortSegments</a></td><td>
Looks for segments that are shorter than tolerance that can be removed. Does not change the domain, but it will change the relative parameterization.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve_Reparameterize">Reparameterize</a></td><td>
Use a linear fractional transformation to reparameterize the NURBS curve. This does not change the curve's domain.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_Reverse">Reverse</a></td><td>
Reverses the direction of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Rotate">Rotate</a></td><td>
Rotates the object about the specified axis. A positive rotation angle results in a counter-clockwise rotation about the axis (right hand rule).
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Scale">Scale</a></td><td>
Scales the object by the specified factor. The scale is centered at the origin.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve_SetEndCondition">SetEndCondition(Boolean, NurbsCurve.NurbsCurveEndConditionType, Point3d, Vector3d)</a></td><td>
Set end condition of a nurbs curve to point, tangent and curvature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_NurbsCurve_SetEndCondition_1">SetEndCondition(Boolean, NurbsCurve.NurbsCurveEndConditionType, Point3d, Vector3d, Vector3d)</a></td><td>
Set end condition of a nurbs curve to point, tangent and curvature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_SetEndPoint">SetEndPoint</a></td><td>
Forces the curve to end at a specified point. Not all curve types support this operation.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_SetStartPoint">SetStartPoint</a></td><td>
Forces the curve to start at a specified point. Not all curve types support this operation.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_SetUserString">SetUserString</a></td><td>
Attach a user string (key,value combination) to this geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Simplify">Simplify</a></td><td>
Returns a geometrically equivalent PolyCurve. 
The PolyCurve has the following properties

1. All the PolyCurve segments are LineCurve, PolylineCurve, ArcCurve, or NurbsCurve.

2. The Nurbs Curves segments do not have fully multiple interior knots.

3. Rational Nurbs curves do not have constant weights.

4. Any segment for which IsLinear() or IsArc() is true is a Line, Polyline segment, or an Arc.

5. Adjacent Colinear or Cocircular segments are combined.

6. Segments that meet with G1-continuity have there ends tuned up so that they meet with G1-continuity to within machine precision.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_SimplifyEnd">SimplifyEnd</a></td><td>
Same as SimplifyCurve, but simplifies only the last two segments at "side" end.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_SpanDomain">SpanDomain</a></td><td>
Get the domain of the curve span with the given index. Use the SpanCount property to test how many spans there are.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Split_4">Split(IEnumerable(Double))</a></td><td>
Splits (divides) the curve at a series of specified parameters. The parameter must be in the interior of the curve's domain.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Split_5">Split(Double)</a></td><td>
Splits (divides) the curve at the specified parameter. The parameter must be in the interior of the curve's domain.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Split">Split(Brep, Double)</a></td><td> **Obsolete. **
Splits a curve into pieces using a polysurface.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Split_2">Split(Surface, Double)</a></td><td> **Obsolete. **
Splits a curve into pieces using a surface.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Split_1">Split(Brep, Double, Double)</a></td><td>
Splits a curve into pieces using a polysurface.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Split_3">Split(Surface, Double, Double)</a></td><td>
Splits a curve into pieces using a surface.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TangentAt">TangentAt</a></td><td>
Evaluates the unit tangent vector at a curve parameter.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ToNurbsCurve">ToNurbsCurve()</a></td><td>
Constructs a NURBS curve representation of this curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ToNurbsCurve_1">ToNurbsCurve(Interval)</a></td><td>
Constructs a NURBS curve representation of this curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ToPolyline">ToPolyline(Int32, Int32, Double, Double, Double, Double, Double, Double, Boolean)</a></td><td>
Gets a polyline approximation of a curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_ToPolyline_1">ToPolyline(Int32, Int32, Double, Double, Double, Double, Double, Double, Boolean, Interval)</a></td><td>
Gets a polyline approximation of a curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Transform">Transform</a></td><td>
Transforms the geometry. If the input Transform has a SimilarityType of OrientationReversing, you may want to consider flipping the transformed geometry after calling this function when it makes sense. For example, you may want to call Flip() on a Brep after transforming it.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Translate">Translate(Vector3d)</a></td><td>
Translates the object along the specified vector.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Translate_1">Translate(Double, Double, Double)</a></td><td>
Translates the object along the specified vector.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Trim_1">Trim(Interval)</a></td><td>
Removes portions of the curve outside the specified interval.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Trim_2">Trim(Double, Double)</a></td><td>
Removes portions of the curve outside the specified interval.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_Trim">Trim(CurveEnd, Double)</a></td><td>
Shortens a curve by a given length
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetArc">TryGetArc(Arc)</a></td><td>
Try to convert this curve into an Arc using RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetArc_1">TryGetArc(Arc, Double)</a></td><td>
Try to convert this curve into an Arc using a custom tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetArc_2">TryGetArc(Plane, Arc)</a></td><td>
Try to convert this curve into an Arc using RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetArc_3">TryGetArc(Plane, Arc, Double)</a></td><td>
Try to convert this curve into an Arc using a custom tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_TryGetCircle">TryGetCircle(Circle)</a></td><td>
Try to convert this curve into a circle using RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_TryGetCircle_1">TryGetCircle(Circle, Double)</a></td><td>
Try to convert this curve into a Circle using a custom tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetEllipse">TryGetEllipse(Ellipse)</a></td><td>
Try to convert this curve into an Ellipse within RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetEllipse_1">TryGetEllipse(Ellipse, Double)</a></td><td>
Try to convert this curve into an Ellipse using a custom tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetEllipse_2">TryGetEllipse(Plane, Ellipse)</a></td><td>
Try to convert this curve into an Ellipse within RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetEllipse_3">TryGetEllipse(Plane, Ellipse, Double)</a></td><td>
Try to convert this curve into an Ellipse using a custom tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Curve_TryGetPlane">TryGetPlane(Plane)</a></td><td>
Test a curve for planarity and return the plane.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetPlane_1">TryGetPlane(Plane, Double)</a></td><td>
Test a curve for planarity and return the plane.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetPolyline">TryGetPolyline(Polyline)</a></td><td>
Several types of Curve can have the form of a polyline including a degree 1 NurbsCurve, a PolylineCurve, and a PolyCurve all of whose segments are some form of polyline. IsPolyline tests a curve to see if it can be represented as a polyline.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Curve_TryGetPolyline_1">TryGetPolyline(Polyline, Double[])</a></td><td>
Several types of Curve can have the form of a polyline including a degree 1 NurbsCurve, a PolylineCurve, and a PolyCurve all of whose segments are some form of polyline. IsPolyline tests a curve to see if it can be represented as a polyline.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr></table>&nbsp;
<a href="#nurbscurve-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
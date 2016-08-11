# Rhino.Geometry Namespace
 

The Geometry namespace contains geometric types used in Rhino. 
Examples are lines, curves, meshes and boundary representations.



## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_AngularDimension">AngularDimension</a></td><td>
Represents a dimension of an entity that can be measured with an angle. 
This entity refers to the geometric element that is independent from the document.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_AnnotationBase">AnnotationBase</a></td><td>
Provides a common base class to all annotation geometry. 
This class refers to the geometric element that is independent from the document.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_ArcCurve">ArcCurve</a></td><td>
Represent arcs and circles. 
ArcCurve.IsCircle returns true if the curve is a complete circle.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_AreaMassProperties">AreaMassProperties</a></td><td>
Contains static initialization methods and allows access to the computed metrics of area, area centroid and area moments in closed planar curves, in meshes, in surfaces, in hatches and in boundary representations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_BezierCurve">BezierCurve</a></td><td>
Represents a Bezier curve. 
Note: as an exception, the bezier curve <b>is not</b> derived from <a href="T_Rhino_Geometry_Curve">Curve</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Brep">Brep</a></td><td>
Boundary Representation. A surface or polysurface along with trim curve information.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_BrepEdge">BrepEdge</a></td><td>
Represents a single edge curve in a Brep object.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_BrepFace">BrepFace</a></td><td>
Provides strongly-typed access to brep faces. 
A Brep face is composed of one surface and trimming curves.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_BrepLoop">BrepLoop</a></td><td>
Represent a single loop in a Brep object. A loop is composed of a list of trim curves.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_BrepRegion">BrepRegion</a></td><td>
Represents a brep topological region that has sides.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_BrepRegionFaceSide">BrepRegionFaceSide</a></td><td>
Represents a side of a <a href="T_Rhino_Geometry_BrepRegion">BrepRegion</a> entity.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_BrepTrim">BrepTrim</a></td><td>
Brep trim information is stored in BrepTrim classes. Brep.Trims is an array of all the trims in the brep. A BrepTrim is derived from CurveProxy so the trim can supply easy to use evaluation tools via the Curve virtual member functions. Note well that the domains and orientations of the curve m_C2[trim.m_c2i] and the trim as a curve may not agree.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_BrepVertex">BrepVertex</a></td><td>
Brep vertex information</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_ClippingPlaneSurface">ClippingPlaneSurface</a></td><td>
Represents a planar surface that is used as clipping plane in viewports.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Curve">Curve</a></td><td>
Represents a base class that is common to most RhinoCommon curve types. 
A curve represents an entity that can be all visited by providing a single parameter, usually called t.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_CurveProxy">CurveProxy</a></td><td>
Provides strongly-typed access to Brep edges.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_DetailView">DetailView</a></td><td>
Represents a view of the model placed on a page layout.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Extrusion">Extrusion</a></td><td>
Represents an extrusion, or objects such as beams or linearly extruded elements, that can be represented by profile curves and two miter planes at the extremes.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a></td><td>
Provides a common base for most geometric classes. This class is abstract.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Hatch">Hatch</a></td><td>
Represents a hatch in planar boundary loop or loops. This is a 2d entity with a plane defining a local coordinate system. The loops, patterns, angles, etc are all in this local coordinate system. The Hatch object manages the plane and loop array Fill definitions are in the HatchPattern or class derived from HatchPattern Hatch has an index to get the pattern definition from the pattern table.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_InstanceDefinitionGeometry">InstanceDefinitionGeometry</a></td><td>
Represents a block definition in a File3dm. This is the same as Rhino.DocObjects.InstanceDefinition, but not associated with a RhinoDoc.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_InstanceReferenceGeometry">InstanceReferenceGeometry</a></td><td>
Represents a reference to the geometry in a block definition.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Interpolator">Interpolator</a></td><td>
Exposes a set of standard numeric interpolation algorithms.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Leader">Leader</a></td><td>
Represents a leader, or an annotation entity with text that resembles an arrow pointing to something. 
This class refers to the geometric element that is independent from the document.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Light">Light</a></td><td>
Represents a light that shines in the modeling space.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_LinearDimension">LinearDimension</a></td><td>
Represents a linear dimension. 
This entity refers to the geometric element that is independent from the document.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_LineCurve">LineCurve</a></td><td>
Represents a linear curve.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Matrix">Matrix</a></td><td>
Represents an arbitrarily sized matrix of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>-precision floating point numbers. If you are working with a 4x4 matrix, then you may want to use the <a href="T_Rhino_Geometry_Transform">Transform</a> class instead.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Mesh">Mesh</a></td><td>
Represents a geometry type that is defined by vertices and faces. 
This is often called a face-vertex mesh.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_MeshingParameters">MeshingParameters</a></td><td>
Represents settings used for creating a mesh representation of a brep or surface.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_MeshPart">MeshPart</a></td><td>
Represents a portion of a mesh for partitioning</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_MeshPoint">MeshPoint</a></td><td>
Represents a point that is found on a mesh.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_MorphControl">MorphControl</a></td><td>
Represents a geometry that is able to control the morphing behaviour of some other geometry.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve</a></td><td>
Represents a Non Uniform Rational B-Splines (NURBS) curve.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface</a></td><td>
Represents a Non Uniform Rational B-Splines (NURBS) surface.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_OrdinateDimension">OrdinateDimension</a></td><td>
Represents the geometry of a dimension that displays a coordinate of a point. 
This class refers to the geometric element that is independent from the document.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Particle">Particle</a></td><td>
Represents a simple particle. 
This base class only defines position and display properties (size, color, bitmap id). You will most likely create a class that derives from this particle class to perform some sort of physical simulation (movement over time or frames).</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_ParticleSystem">ParticleSystem</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_PlaneSurface">PlaneSurface</a></td><td>
Represents a plane surface, with plane and two intervals.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Point">Point</a></td><td>
Represents a geometric point. 
This is fundamentally a class that derives from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a> and contains a single <a href="T_Rhino_Geometry_Point3d">Point3d</a> location.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Point3dGrid">Point3dGrid</a></td><td>
Represents a rectangular grid of 3D points.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_PointCloud">PointCloud</a></td><td>
Represents a collection of coordinates with optional normal vectors and colors.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_PointCloudItem">PointCloudItem</a></td><td>
Represents a single item in a pointcloud. A PointCloud item always has a location, but it has an optional normal vector and color.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_PolyCurve">PolyCurve</a></td><td>
Represents a curve that is the result of joining several (possibly different) types of curves.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Polyline">Polyline</a></td><td>
Represents an ordered set of points connected by linear segments. 
Polylines are closed if start and end points coincide.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_PolylineCurve">PolylineCurve</a></td><td>
Represents the geometry of a set of linked line segments. 
This is fundamentally a class that derives from <a href="T_Rhino_Geometry_Curve">Curve</a> and internally contains a <a href="T_Rhino_Geometry_Polyline">Polyline</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_RadialDimension">RadialDimension</a></td><td>
Represents a dimension of a circular entity that can be measured with radius or diameter. 
This entity refers to the geometric element that is independent from the document.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_RevSurface">RevSurface</a></td><td>
Represents a surface of revolution. 
Revolutions can be incomplete (they can form arcs).</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_RTree">RTree</a></td><td>
Represents a spatial search structure based on implementations of the R-tree algorithm by Toni Gutman.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_RTreeEventArgs">RTreeEventArgs</a></td><td>
Represents event data that is passed when when an item that meets certain criteria is found and the passed RTree event is raised.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_SpaceMorph">SpaceMorph</a></td><td>
Represents a spacial, Euclidean morph.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_SumSurface">SumSurface</a></td><td>
Represents a sum surface, or an extrusion of a curve along a curved path.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Surface">Surface</a></td><td>
Represents a base class that is common to most RhinoCommon surface types. 
A surface represents an entity that can be all visited by providing two independent parameters, usually called (u, v), or sometimes (s, t).</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_SurfaceCurvature">SurfaceCurvature</a></td><td>
Maintains computed information for surface curvature evaluation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_SurfaceProxy">SurfaceProxy</a></td><td>
Provides a base class to brep faces and other surface proxies.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_SweepOneRail">SweepOneRail</a></td><td>
Utility class for generating breps by sweeping cross section curves over a single rail curve.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_SweepTwoRail">SweepTwoRail</a></td><td>
Utility class for generating breps by sweeping cross section curves over two rail curves.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_TextDot">TextDot</a></td><td>
Represents a text dot, or an annotation entity with text that always faces the camera and always has the same size. 
This class refers to the geometric element that is independent from the document.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_TextEntity">TextEntity</a></td><td>
Represents text geometry. 
This class refers to the geometric element that is independent from the document.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_Unroller">Unroller</a></td><td>
Represents the operation of unrolling a single surface.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Geometry_VolumeMassProperties">VolumeMassProperties</a></td><td>
Contains static initialization methods and allows access to the computed metrics of volume, volume centroid and volume moments in in solid meshes, in solid surfaces and in solid (closed) boundary representations.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Arc">Arc</a></td><td>
Represents the value of a plane, two angles and a radius in a subcurve of a three-dimensional circle. 
The curve is parameterized by an angle expressed in radians. For an IsValid arc the total subtended angle AngleRadians() = Domain()(1) - Domain()(0) must satisfy 0 < AngleRadians() < 2*Pi

The parameterization of the Arc is inherited from the Circle it is derived from. In particular

t -> center + cos(t)*radius*xaxis + sin(t)*radius*yaxis

where xaxis and yaxis, (part of Circle.Plane) form an othonormal frame of the plane containing the circle.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a></td><td>
Represents the value of two points in a bounding box defined by the two extreme corner points. 
This box is therefore aligned to the world X, Y and Z axes.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Box">Box</a></td><td>
Represents the value of a plane and three intervals in an orthogonal, oriented box that is not necessarily parallel to the world Y, X, Z axes.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Circle">Circle</a></td><td>
Represents a circle in 3D. 
The values used are a radius and an orthonormal frame of the plane containing the circle, with origin at the center.

The circle is parameterized by radians from 0 to 2 Pi given by

t -> center + cos(t)*radius*xaxis + sin(t)*radius*yaxis

where center, xaxis and yaxis define the orthonormal frame of the circle plane.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_ComponentIndex">ComponentIndex</a></td><td>
Represents an index of an element contained in another object.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Cone">Cone</a></td><td>
Represents the center plane, radius and height values in a right circular cone.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_ControlPoint">ControlPoint</a></td><td>
Represents control-point geometry with three-dimensional position and weight.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Cylinder">Cylinder</a></td><td>
Represents the values of a plane, a radius and two heights -on top and beneath- that define a right circular cylinder.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Ellipse">Ellipse</a></td><td>
Represents the values of a plane and the two semiaxes radii in an ellipse.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Interval">Interval</a></td><td>
Represents an interval in one-dimensional space, that is defined as two extrema or bounds.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Line">Line</a></td><td>
Represents the value of start and end points in a single line segment.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_MeshFace">MeshFace</a></td><td>
Represents the values of the four indices of a mesh face quad. 
If the third and fourth values are the same, this face represents a triangle.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Plane">Plane</a></td><td>
Represents the value of a center point and two axes in a plane in three dimensions.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Point2d">Point2d</a></td><td>
Represents the two coordinates of a point in two-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>-precision floating point numbers.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Point2f">Point2f</a></td><td>
Represents the two coordinates of a point in two-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>-precision floating point numbers.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Point3d">Point3d</a></td><td>
Represents the three coordinates of a point in three-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>-precision floating point values.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Point3f">Point3f</a></td><td>
Represents the three coordinates of a point in three-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>-precision floating point numbers.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Point4d">Point4d</a></td><td>
Represents the four coordinates of a point in four-dimensional space. 
The W (fourth) dimension is often considered the weight of the point as seen in 3D space.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Quaternion">Quaternion</a></td><td>
Represents the four coefficient values in a quaternion. 
The first value <i>a</i> is the real part, while the rest multipies <i>i</i>, <i>j</i> and <i>k</i>, that are imaginary.

quaternion = a + bi + cj + dk</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Ray3d">Ray3d</a></td><td>
Represents an immutable ray in three dimensions, using position and direction.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Rectangle3d">Rectangle3d</a></td><td>
Represents the values of a plane and two intervals that form an oriented rectangle in three dimensions.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Sphere">Sphere</a></td><td>
Represents the plane and radius values of a sphere.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Torus">Torus</a></td><td>
Represents the value of a plane and two radii in a torus that is oriented in three-dimensional space.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Transform">Transform</a></td><td>
Represents the values in a 4x4 transform matrix. 
This is parallel to C++ ON_Xform.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Vector2d">Vector2d</a></td><td>
Represents the two components of a vector in two-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>-precision floating point numbers.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Vector2f">Vector2f</a></td><td>
Represents the two components of a vector in two-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>-precision floating point numbers.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Vector3d">Vector3d</a></td><td>
Represents the three components of a vector in three-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>-precision floating point numbers.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Geometry_Vector3f">Vector3f</a></td><td>
Represents the three components of a vector in three-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>-precision floating point numbers.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_BlendContinuity">BlendContinuity</a></td><td>
Used in curve and surface blending functions</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_BrepLoopType">BrepLoopType</a></td><td>
Each brep loop has a defined type, e.g. outer, inner or point on surface.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_BrepSolidOrientation">BrepSolidOrientation</a></td><td>
Enumerates all possible Solid Orientations for a Brep.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_BrepTrimType">BrepTrimType</a></td><td>
Each brep trim has a defined type.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_ComponentIndexType">ComponentIndexType</a></td><td>
Defines enumerated values to represent component index types.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_Continuity">Continuity</a></td><td>
Provides enumerated values for continuity along geometry, such as continuous first derivative or continuous unit tangent and curvature.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_Rhino_Geometry_CurveEnd">CurveEnd</a></td><td>
Defines the extremes of a curve through a flagged enumeration.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_CurveEvaluationSide">CurveEvaluationSide</a></td><td>
Defines enumerated values for the options that defines a curve evaluation side when evaluating kinks.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_CurveExtensionStyle">CurveExtensionStyle</a></td><td>
Defines enumerated values for styles to use during curve extension, such as "Line", "Arc" or "Smooth".</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_CurveKnotStyle">CurveKnotStyle</a></td><td>
Defines enumerated values for knot spacing styles in interpolated curves.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_CurveOffsetCornerStyle">CurveOffsetCornerStyle</a></td><td>
Defines enumerated values for all implemented corner styles in curve offsets.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_CurveOrientation">CurveOrientation</a></td><td>
Defines enumerated values for closed curve orientations.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_CurveSimplifyOptions">CurveSimplifyOptions</a></td><td>
Enumerates the options to use when simplifying a curve.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_EdgeAdjacency">EdgeAdjacency</a></td><td>
Enumerates all possible Topological Edge adjacency types.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_ExtrudeCornerType">ExtrudeCornerType</a></td><td>
Corner types used for creating a tapered extrusion</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_IsoStatus">IsoStatus</a></td><td>
Defines enumerated values for isoparametric curve direction on a surface, such as X or Y, and curve sides, such as North or West boundary. 
Note: odd values are all x-constant; even values > 0 are all y-constant.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_LightStyle">LightStyle</a></td><td>
Defines enumerated values to represent light styles or types, such as directional or spotlight.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_LoftType">LoftType</a></td><td>
Specifies enumerated constants for all supported loft types.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_MeshingParameterStyle">MeshingParameterStyle</a></td><td>
Type of Mesh Parameters used by the RhinoDoc for meshing objects</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_MeshType">MeshType</a></td><td>
Defines enumerated values for various mesh types.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_PipeCapMode">PipeCapMode</a></td><td>
Defines styles used for creating Brep pipes.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_PlaneFitResult">PlaneFitResult</a></td><td>
Enumerates all possible outcomes of a Least-Squares plane fitting operation.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_PointContainment">PointContainment</a></td><td>
Defines enumerated values for closed curve/point spatial relationships.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_PointFaceRelation">PointFaceRelation</a></td><td>
Enumerates the possible point/BrepFace spatial relationships.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_RegionContainment">RegionContainment</a></td><td>
Defines enumerated values for closed curve/closed curve relationships.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_TextJustification">TextJustification</a></td><td>
Specifies enumerated constants used to indicate the internal alignment and justification of text.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Geometry_TransformSimilarityType">TransformSimilarityType</a></td><td>
Lists all possible outcomes for transform similarity.</td></tr></table>&nbsp;

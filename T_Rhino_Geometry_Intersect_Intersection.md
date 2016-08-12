# Intersection Class
 

Provides static methods for the computation of intersections, projections, sections and similar.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Intersect.Intersection<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static class Intersection
```

**VB**<br />
``` VB
Public NotInheritable Class Intersection
```

The Intersection type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_BrepBrep">BrepBrep</a></td><td>
Intersects two Breps.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_BrepPlane">BrepPlane</a></td><td>
Intersects a Brep with an (infinite) plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_BrepSurface">BrepSurface</a></td><td>
Intersects a Brep and a Surface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_CurveBrep">CurveBrep</a></td><td>
Intersects a curve with a Brep. This function returns the 3D points of intersection and 3D overlap curves. If an error occurs while processing overlap curves, this function will return false, but it will still provide partial results.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_CurveBrepFace">CurveBrepFace</a></td><td>
Intersects a curve with a Brep face.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_CurveCurve">CurveCurve</a></td><td>
Finds the intersections between two curves.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_CurveLine">CurveLine</a></td><td>
Intersects a curve and an infinite line.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_CurvePlane">CurvePlane</a></td><td>
Intersects a curve with an (infinite) plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_CurveSelf">CurveSelf</a></td><td>
Finds the places where a curve intersects itself.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_CurveSurface_1">CurveSurface(Curve, Surface, Double, Double)</a></td><td>
Intersects a curve and a surface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_CurveSurface">CurveSurface(Curve, Interval, Surface, Double, Double)</a></td><td>
Intersects a (sub)curve and a surface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_LineBox">LineBox(Line, BoundingBox, Double, Interval)</a></td><td>
Intersects an infinite line and an axis aligned bounding box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_LineBox_1">LineBox(Line, Box, Double, Interval)</a></td><td>
Intersects an infinite line with a box volume.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_LineCircle">LineCircle</a></td><td>
Intersects a line with a circle using exact calculations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_LineCylinder">LineCylinder</a></td><td>
Intersects a line with a cylinder using exact calculations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_LineLine">LineLine(Line, Line, Double, Double)</a></td><td>
Finds the closest point between two infinite lines.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_LineLine_1">LineLine(Line, Line, Double, Double, Double, Boolean)</a></td><td>
Intersects two lines.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_LinePlane">LinePlane</a></td><td>
Intersects a line and a plane. This function only returns true if the intersection result is a single point (i.e. if the line is coincident with the plane then no intersection is assumed).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_LineSphere">LineSphere</a></td><td>
Intersects a line with a sphere using exact calculations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_MeshLine">MeshLine</a></td><td>
Finds the intersection of a mesh and a line</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_MeshMeshAccurate">MeshMeshAccurate</a></td><td>
Intersects two meshes. Overlaps and near misses are handled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_MeshMeshFast">MeshMeshFast</a></td><td>
Quickly intersects two meshes. Overlaps and near misses are ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_MeshPlane">MeshPlane(Mesh, Plane)</a></td><td>
Intersects a mesh with an (infinite) plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_MeshPlane_1">MeshPlane(Mesh, IEnumerable(Plane))</a></td><td>
Intersects a mesh with a collection of (infinite) planes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_MeshPolyline">MeshPolyline</a></td><td>
Finds the intersection of a mesh and a polyline.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_MeshRay">MeshRay(Mesh, Ray3d)</a></td><td>
Finds the first intersection of a ray with a mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_MeshRay_1">MeshRay(Mesh, Ray3d, Int32[])</a></td><td>
Finds the first intersection of a ray with a mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_PlaneCircle">PlaneCircle</a></td><td>
Intersects a plane with a circle using exact calculations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_PlanePlane">PlanePlane</a></td><td>
Intersects two planes and return the intersection line. If the planes are parallel or coincident, no intersection is assumed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_PlanePlanePlane">PlanePlanePlane</a></td><td>
Intersects three planes to find the single point they all share.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_PlaneSphere">PlaneSphere</a></td><td>
Intersects a plane with a sphere using exact calculations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_ProjectPointsToBreps">ProjectPointsToBreps</a></td><td>
Projects points onto breps.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_ProjectPointsToBrepsEx">ProjectPointsToBrepsEx</a></td><td>
Projects points onto breps.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_ProjectPointsToMeshes">ProjectPointsToMeshes</a></td><td>
Projects points onto meshes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_ProjectPointsToMeshesEx">ProjectPointsToMeshesEx</a></td><td>
Projects points onto meshes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_RayShoot">RayShoot</a></td><td>
Computes point intersections that occur when shooting a ray to a collection of surfaces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_SphereSphere">SphereSphere</a></td><td>
Intersects two spheres using exact calculations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Intersect_Intersection_SurfaceSurface">SurfaceSurface</a></td><td>
Intersects two Surfaces.</td></tr></table>&nbsp;
<a href="#intersection-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />
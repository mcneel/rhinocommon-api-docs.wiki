# Extrusion Class
 

Represents an extrusion, or objects such as beams or linearly extruded elements, that can be represented by profile curves and two miter planes at the extremes.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_Runtime_CommonObject">Rhino.Runtime.CommonObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Geometry_GeometryBase">Rhino.Geometry.GeometryBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rhino.Geometry.Extrusion<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class Extrusion : Surface
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class Extrusion
	Inherits Surface
```

The Extrusion type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion__ctor">Extrusion()</a></td><td>
Initializes a new instance of the Extrusion class.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_Extrusion__ctor_1">Extrusion(SerializationInfo, StreamingContext)</a></td><td>
Protected serialization constructor.</td></tr></table>&nbsp;
<a href="#extrusion-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_CapCount">CapCount</a></td><td>
Gets the amount of capping surfaces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_HasBrepForm">HasBrepForm</a></td><td>
Returns true if the Brep.TryConvertBrep function will be successful for this object
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_HasUserData">HasUserData</a></td><td>
Gets true if this class has any custom information attached to it through UserData.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_IsCappedAtBottom">IsCappedAtBottom</a></td><td>
Gets a value indicating whether the surface that fills the bottom profile is existing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_IsCappedAtTop">IsCappedAtTop</a></td><td>
Gets a value indicating whether the surface that fills the top profile is existing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDeformable">IsDeformable</a></td><td>
true if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDocumentControlled">IsDocumentControlled</a></td><td>
If true this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_IsMiteredAtEnd">IsMiteredAtEnd</a></td><td>
Gets a value indicating whether a miter plane at the end is defined.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_IsMiteredAtStart">IsMiteredAtStart</a></td><td>
Returns a value indicating whether a miter plane at start is defined.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_IsSolid">IsSolid</a></td><td>
Gets a value indicating whether there is no gap among all surfaces constructing this object.
 (Overrides <a href="P_Rhino_Geometry_Surface_IsSolid">Surface.IsSolid</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_IsValid">IsValid</a></td><td>
Tests an object to see if it is valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_MiterPlaneNormalAtEnd">MiterPlaneNormalAtEnd</a></td><td>
Gets or sets the normal of the miter plane at the end in profile coordinates. In profile coordinates, 0,0,1 always maps to the extrusion axis</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_MiterPlaneNormalAtStart">MiterPlaneNormalAtStart</a></td><td>
Gets or sets the normal of the miter plane at the start in profile coordinates. In profile coordinates, 0,0,1 always maps to the extrusion axis</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_ObjectType">ObjectType</a></td><td>
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_PathEnd">PathEnd</a></td><td>
Gets the end point of the path.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_PathStart">PathStart</a></td><td>
Gets the start point of the path.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_PathTangent">PathTangent</a></td><td>
Gets the up vector of the path.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Extrusion_ProfileCount">ProfileCount</a></td><td>
Gets the amount of profile curves.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserData">UserData</a></td><td>
List of custom information that is attached to this class.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserDictionary">UserDictionary</a></td><td>
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use sharable set of information.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_UserStringCount">UserStringCount</a></td><td>
Gets the amount of user strings.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr></table>&nbsp;
<a href="#extrusion-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_AddInnerProfile">AddInnerProfile</a></td><td>
Adds an inner profile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Surface_ClosestPoint">ClosestPoint</a></td><td>
Input the parameters of the point on the surface that is closest to testPoint.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_ClosestSide">ClosestSide</a></td><td>
Gets the side that is closest, in terms of 3D-distance, to a U and V parameter.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_ComponentIndex">ComponentIndex</a></td><td>
If this piece of geometry is a component in something larger, like a BrepEdge in a Brep, then this function returns the component index.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_ConstructConstObject">ConstructConstObject</a></td><td>
Assigns a parent object and a subobject index to this.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Extrusion_Create">Create</a></td><td>
Creates an extrusion of a 3d curve (which must be planar) and a height.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Extrusion_CreateCylinderExtrusion">CreateCylinderExtrusion</a></td><td>
Gets an extrusion form of a cylinder.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Extrusion_CreatePipeExtrusion">CreatePipeExtrusion</a></td><td>
Gets an extrusion form of a pipe.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Surface_CurvatureAt">CurvatureAt</a></td><td>
Computes the curvature at the given UV coordinate.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Degree">Degree</a></td><td>
Returns the maximum algebraic degree of any span (or a good estimate if curve spans are not algebraic).
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.

 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Domain">Domain</a></td><td>
Gets the domain in a direction.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Duplicate">Duplicate</a></td><td>
Constructs a deep (full) copy of this object.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_DuplicateShallow">DuplicateShallow</a></td><td>
Constructs a light copy of this object. By "light", it is meant that the same underlying data is used until something is done to attempt to change it. For example, you could have a shallow copy of a very heavy mesh object and the same underlying data will be used when doing things like inspecting the number of faces on the mesh. If you modify the location of one of the mesh vertices, the shallow copy will create a full duplicate of the underlying mesh data and the shallow copy will become a deep copy.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_EnsurePrivateCopy">EnsurePrivateCopy</a></td><td>
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Evaluate">Evaluate</a></td><td>
Evaluates a surface mathematically.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Extend">Extend</a></td><td>
Extends an untrimmed surface along one edge.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize()</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_Finalize">Finalize()</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Fit">Fit</a></td><td>
Fits a new surface through an existing surface.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Surface_FrameAt">FrameAt</a></td><td>
Computes the orient plane on a surface given a U and V parameter. 
This is the simple evaluation call with no error handling.

 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox_3">GetBoundingBox(Boolean)</a></td><td>
Boundingbox solver. Gets the world axis aligned boundingbox for the geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox">GetBoundingBox(Plane)</a></td><td>
Aligned Boundingbox solver. Gets the plane aligned boundingbox.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox_2">GetBoundingBox(Transform)</a></td><td>
Aligned Boundingbox solver. Gets the world axis aligned boundingbox for the transformed geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox_1">GetBoundingBox(Plane, Box)</a></td><td>
Aligned Boundingbox solver. Gets the plane aligned boundingbox.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_GetMesh">GetMesh</a></td><td>
Obtains a reference to a specified type of mesh for this extrusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_GetNextDiscontinuity">GetNextDiscontinuity</a></td><td>
Searches for a derivative, tangent, or curvature discontinuity.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_GetObjectData">GetObjectData</a></td><td>
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_GetPathPlane">GetPathPlane</a></td><td>
Gets the 3D plane perpendicular to the path at a normalized path parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_GetProfilePlane">GetProfilePlane</a></td><td>
Gets the 3D plane containing the profile curve at a normalized path parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_GetProfileTransformation">GetProfileTransformation</a></td><td>
Gets the transformation that maps the xy profile curve to its 3d location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_GetSpanVector">GetSpanVector</a></td><td>
Gets array of span "knots".
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Surface_GetSurfaceSize">GetSurfaceSize</a></td><td>
Gets an estimate of the size of the rectangle that would be created if the 3d surface where flattened into a rectangle.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetUserString">GetUserString</a></td><td>
Gets user string from this geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetUserStrings">GetUserStrings</a></td><td>
Gets a copy of all (user key string, user value string) pairs attached to this geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_GetWireframe">GetWireframe</a></td><td>
Constructs all the Wireframe curves for this Extrusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_HasNurbsForm">HasNurbsForm</a></td><td>
Is there a NURBS surface representation of this surface.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_InterpolatedCurveOnSurface">InterpolatedCurveOnSurface</a></td><td>
Constructs an interpolated curve on a surface, using 3D points.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_InterpolatedCurveOnSurfaceUV">InterpolatedCurveOnSurfaceUV</a></td><td>
Constructs an interpolated curve on a surface, using 2D surface points.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsAtSeam">IsAtSeam</a></td><td>
Tests if a surface parameter value is at a seam.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsAtSingularity">IsAtSingularity</a></td><td>
Tests if a surface parameter value is at a singularity.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsClosed">IsClosed</a></td><td>
Gets a value indicating if the surface is closed in a direction.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsCone">IsCone()</a></td><td>
Determines if the surface is a portion of a cone within RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsCone_1">IsCone(Double)</a></td><td>
Determines if the surface is a portion of a cone within a given tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsContinuous">IsContinuous</a></td><td>
Tests continuity at a surface parameter value.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsCylinder">IsCylinder()</a></td><td>
Determines if the surface is a portion of a cylinder within RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsCylinder_1">IsCylinder(Double)</a></td><td>
Determines if the surface is a portion of a cylinder within a given tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsIsoparametric">IsIsoparametric(BoundingBox)</a></td><td>
Determines if a 2d bounding box is iso-parameteric in the parameter space of this surface.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsIsoparametric_1">IsIsoparametric(Curve)</a></td><td>
Determines if a 2d curve is iso-parameteric in the parameter space of this surface.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsIsoparametric_2">IsIsoparametric(Curve, Interval)</a></td><td>
Determines if a 2D curve is iso-parameteric in the parameter space of this surface.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Surface_IsoCurve">IsoCurve</a></td><td>
Gets isoparametric curve.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsPeriodic">IsPeriodic</a></td><td>
Gets a value indicating if thr surface is periodic in a direction (default is false).
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Surface_IsPlanar">IsPlanar()</a></td><td>
Tests a surface to see if it is planar to zero tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsPlanar_1">IsPlanar(Double)</a></td><td>
Tests a surface to see if it is planar to a given tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsSingular">IsSingular</a></td><td>
true if surface side is collapsed to a point.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsSphere">IsSphere()</a></td><td>
Determines if the surface is a portion of a sphere within RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsSphere_1">IsSphere(Double)</a></td><td>
Determines if the surface is a portion of a sphere within a given tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsTorus">IsTorus()</a></td><td>
Determines if the surface is a portion of a torus within RhinoMath.ZeroTolerance.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_IsTorus_1">IsTorus(Double)</a></td><td>
Determines if the surface is a portion of a torus within a given tolerance.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_IsValidWithLog">IsValidWithLog</a></td><td>
Determines if an object is valid. Also provides a report on errors if this object happens not to be valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_MakeDeformable">MakeDeformable</a></td><td>
If possible, converts the object into a form that can be accurately modified with "squishy" transformations like projections, shears, an non-uniform scaling.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_MemoryEstimate">MemoryEstimate</a></td><td>
Computes an estimate of the number of bytes that this object is using in memory.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_NonConstOperation">NonConstOperation</a></td><td>
For derived classes implementers. 
Defines the necessary implementation to free the instance from being const.

 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Surface_NormalAt">NormalAt</a></td><td>
Computes the surface normal at a point. 
This is the simple evaluation call - it does not support error handling.

 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Offset">Offset</a></td><td>
Constructs a new surface which is offset from the current surface.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_GeometryBase_OnSwitchToNonConst">OnSwitchToNonConst</a></td><td>
Is called when a non-const operation occurs.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_PathLineCurve">PathLineCurve</a></td><td>
Gets the line-like curve that is the conceptual axis of the extrusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_PointAt">PointAt</a></td><td>
Evaluates a point at a given parameter.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_Profile3d">Profile3d(ComponentIndex)</a></td><td>
Gets one of the profiles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_Profile3d_1">Profile3d(Int32, Double)</a></td><td>
Gets a transversal isocurve of the extruded profile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_ProfileIndex">ProfileIndex</a></td><td>
Gets the index of the profile curve at a domain related to a parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Pullback">Pullback(Curve, Double)</a></td><td>
Pulls a 3d curve back to the surface's parameter space.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Pullback_1">Pullback(Curve, Double, Interval)</a></td><td>
Pulls a 3d curve back to the surface's parameter space.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Pushup">Pushup(Curve, Double)</a></td><td>
Computes a 3d curve that is the composite of a 2d curve and the surface map.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Pushup_1">Pushup(Curve, Double, Interval)</a></td><td>
Computes a 3d curve that is the composite of a 2d curve and the surface map.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Rebuild">Rebuild</a></td><td>
Rebuilds an existing surface to a given degree and point count.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Reverse">Reverse(Int32)</a></td><td>
Reverses parameterization Domain changes from [a,b] to [-b,-a]
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Reverse_1">Reverse(Int32, Boolean)</a></td><td>
Same as Reverse, but if inPlace is set to true this Surface is modified instead of a new copy being created.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Rotate">Rotate</a></td><td>
Rotates the object about the specified axis. A positive rotation angle results in a counter-clockwise rotation about the axis (right hand rule).
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Scale">Scale</a></td><td>
Scales the object by the specified factor. The scale is centered at the origin.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_SetDomain">SetDomain</a></td><td>
Sets the domain in a direction.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_SetOuterProfile">SetOuterProfile</a></td><td>
Sets the outer profile of the extrusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_SetPathAndUp">SetPathAndUp</a></td><td>
Allows to set the two points at the extremes and the up vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_SetUserString">SetUserString</a></td><td>
Attach a user string (key,value combination) to this geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_ShortPath">ShortPath</a></td><td>
Constructs a geodesic between 2 points, used by ShortPath command in Rhino.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_SpanCount">SpanCount</a></td><td>
Gets number of smooth nonempty spans in the parameter direction.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Split">Split</a></td><td>
Splits (divides) the surface into two parts at the specified parameter
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_ToBrep">ToBrep()</a></td><td>
Converts the surface into a Brep.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_ToBrep">ToBrep(Boolean)</a></td><td>
Constructs a brep form of the extrusion. The outer profile is always the first face of the brep. If there are inner profiles, additional brep faces are created for each profile. If the outer profile is closed, then end caps are added as the last two faces of the brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_ToNurbsSurface">ToNurbsSurface()</a></td><td>
Gets a NURBS surface representation of this surface. Default tolerance of 0.0 is used.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_ToNurbsSurface_1">ToNurbsSurface(Double, Int32)</a></td><td>
Gets a NURBS surface representation of this surface.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Transform">Transform</a></td><td>
Transforms the geometry. If the input Transform has a SimilarityType of OrientationReversing, you may want to consider flipping the transformed geometry after calling this function when it makes sense. For example, you may want to call Flip() on a Brep after transforming it.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Translate">Translate(Vector3d)</a></td><td>
Translates the object along the specified vector.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Translate_1">Translate(Double, Double, Double)</a></td><td>
Translates the object along the specified vector.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Transpose">Transpose()</a></td><td>
Transposes surface parameterization (swap U and V)
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Transpose_1">Transpose(Boolean)</a></td><td>
Transposes surface parameterization (swap U and V)
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_Trim">Trim</a></td><td>
Constructs a sub-surface that covers the specified UV trimming domain.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_TryGetCone">TryGetCone(Cone)</a></td><td>
Tests a surface to see if it is a portion of a cone within RhinoMath.ZeroTolerance and return the cone.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_TryGetCone_1">TryGetCone(Cone, Double)</a></td><td>
Tests a surface to see if it is a portion of a cone and returns the cone.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_TryGetCylinder">TryGetCylinder(Cylinder)</a></td><td>
Tests a surface to see if it is a portion of a cylinder within RhinoMath.ZeroTolerance and return the cylinder.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_TryGetCylinder_1">TryGetCylinder(Cylinder, Double)</a></td><td>
Tests a surface to see if it is a portion of a cylinder and return the cylinder.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_TryGetPlane">TryGetPlane(Plane)</a></td><td>
Tests a surface for planarity and return the plane.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Surface_TryGetPlane_1">TryGetPlane(Plane, Double)</a></td><td>
Tests a surface for planarity and return the plane.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_TryGetSphere">TryGetSphere(Sphere)</a></td><td>
Test a surface to see if it is a portion of a sphere and return the sphere.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_TryGetSphere_1">TryGetSphere(Sphere, Double)</a></td><td>
Test a surface to see if it is a portion of a sphere and return the sphere.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_TryGetTorus">TryGetTorus(Torus)</a></td><td>
Tests a surface to see if it is a portion of a torus within RhinoMath.ZeroTolerance and returns the torus.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Surface_TryGetTorus_1">TryGetTorus(Torus, Double)</a></td><td>
Tests a surface to see if it is a portion of a torus and returns the torus.
 (Inherited from <a href="T_Rhino_Geometry_Surface">Surface</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_WallEdge">WallEdge</a></td><td>
Gets one of the longitudinal curves along the beam or extrusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Extrusion_WallSurface">WallSurface</a></td><td>
Gets one of the longitudinal surfaces of the extrusion.</td></tr></table>&nbsp;
<a href="#extrusion-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
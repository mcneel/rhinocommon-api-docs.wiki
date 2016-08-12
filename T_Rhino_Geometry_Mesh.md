# Mesh Class
 

Represents a geometry type that is defined by vertices and faces. 
This is often called a face-vertex mesh.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_Runtime_CommonObject">Rhino.Runtime.CommonObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Geometry_GeometryBase">Rhino.Geometry.GeometryBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rhino.Geometry.Mesh<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class Mesh : GeometryBase
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class Mesh
	Inherits GeometryBase
```

The Mesh type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Mesh__ctor">Mesh()</a></td><td>
Initializes a new empty mesh.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_Mesh__ctor_1">Mesh(SerializationInfo, StreamingContext)</a></td><td>
Protected constructor for internal use.</td></tr></table>&nbsp;
<a href="#mesh-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_ComponentStates">ComponentStates</a></td><td>
Gets access to the vertex hidden/visibility collection in this mesh. This is a runtime property and it is not saved in the 3dm file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_DisjointMeshCount">DisjointMeshCount</a></td><td>
Gets the number of disjoint (topologically unconnected) pieces in this mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_FaceNormals">FaceNormals</a></td><td>
Gets access to the face normal collection in this mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_Mesh_Faces">Faces</a></td><td>
Gets access to the mesh face list.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_HasBrepForm">HasBrepForm</a></td><td>
Returns true if the Brep.TryConvertBrep function will be successful for this object
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_HasCachedTextureCoordinates">HasCachedTextureCoordinates</a></td><td>
Will return true if SetCachedTextureCoordinates has been called; otherwise will return false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_HasUserData">HasUserData</a></td><td>
Gets true if this class has any custom information attached to it through UserData.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_IsClosed">IsClosed</a></td><td>
Gets a value indicating whether a mesh is considered to be closed (solid). A mesh is considered solid when every mesh edge borders two or more faces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDeformable">IsDeformable</a></td><td>
true if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDocumentControlled">IsDocumentControlled</a></td><td>
If true this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_IsValid">IsValid</a></td><td>
Tests an object to see if it is valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_Ngons">Ngons</a></td><td>
Gets access to the mesh ngon list. 
Ngons represent groups of Faces (triangles + quads).

Faces are used to tessellate an Ngon internally.

When a triangle or quad is referenced in the Ngon list, it is no longer visualized and conceived as a single entity, but takes part of the Ngon.

If you need to get access to both Ngons and the faces that are not referenced by Ngons, that is, all polygons that are visible in the mesh, then use the <a href="M_Rhino_Geometry_Mesh_GetNgonAndFacesEnumerable">GetNgonAndFacesEnumerable()</a> helper method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_Mesh_Normals">Normals</a></td><td>
Gets access to the vertex normal collection in this mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_ObjectType">ObjectType</a></td><td>
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_PartitionCount">PartitionCount</a></td><td>
Number of partition information chunks stored on this mesh based on the last call to CreatePartitions</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_TextureCoordinates">TextureCoordinates</a></td><td>
Gets access to the vertex texture coordinate collection in this mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_TopologyEdges">TopologyEdges</a></td><td>
Gets the <a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList</a> object associated with this mesh. 
This object stores edge connectivity.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_TopologyVertices">TopologyVertices</a></td><td>
Gets the <a href="T_Rhino_Geometry_Collections_MeshTopologyVertexList">MeshTopologyVertexList</a> object associated with this mesh. 
This object stores vertex connectivity and the indices of vertices that were unified while computing the edge topology.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserData">UserData</a></td><td>
List of custom information that is attached to this class.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserDictionary">UserDictionary</a></td><td>
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use sharable set of information.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_UserStringCount">UserStringCount</a></td><td>
Gets the amount of user strings.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_VertexColors">VertexColors</a></td><td>
Gets access to the (optional) vertex color collection in this mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_Mesh_Vertices">Vertices</a></td><td>
Gets access to the vertices set of this mesh.</td></tr></table>&nbsp;
<a href="#mesh-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Mesh_Append">Append</a></td><td>
Appends a copy of another mesh to this one and updates indices of appended mesh parts.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ClearSurfaceData">ClearSurfaceData</a></td><td>
Removes surface parameters, curvature parameters and surface statistics from the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ClearTextureData">ClearTextureData</a></td><td>
Removes all texture coordinate information from this mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ClosestMeshPoint">ClosestMeshPoint</a></td><td>
Gets the point on the mesh that is closest to a given test point. Similar to the ClosestPoint function except this returns a MeshPoint class which includes extra information beyond just the location of the closest point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ClosestPoint">ClosestPoint(Point3d)</a></td><td>
Gets the point on the mesh that is closest to a given test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ClosestPoint_2">ClosestPoint(Point3d, Point3d, Double)</a></td><td>
Gets the point on the mesh that is closest to a given test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ClosestPoint_1">ClosestPoint(Point3d, Point3d, Vector3d, Double)</a></td><td>
Gets the point on the mesh that is closest to a given test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_CollapseFacesByArea">CollapseFacesByArea</a></td><td>
Collapses multiple mesh faces, with areas less than LessThanArea and greater than GreaterThanArea, based on the principles found in Stan Melax's mesh reduction PDF, see http://pomax.nihongoresources.com/downloads/PolygonReduction.pdf</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_CollapseFacesByByAspectRatio">CollapseFacesByByAspectRatio</a></td><td>
Collapses a multiple mesh faces, determined by face aspect ratio, based on criteria found in Stan Melax's polygon reduction, see http://pomax.nihongoresources.com/downloads/PolygonReduction.pdf</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_CollapseFacesByEdgeLength">CollapseFacesByEdgeLength</a></td><td>
Collapses multiple mesh faces, with greater/less than edge length, based on the principles found in Stan Melax's mesh reduction PDF, see http://pomax.nihongoresources.com/downloads/PolygonReduction.pdf</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ColorAt">ColorAt(MeshPoint)</a></td><td>
Evaluate a mesh color at a set of barycentric coordinates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ColorAt_1">ColorAt(Int32, Double, Double, Double, Double)</a></td><td>
Evaluate a mesh normal at a set of barycentric coordinates. Barycentric coordinates must be assigned in accordance with the rules as defined by <a href="P_Rhino_Geometry_MeshPoint_T">MeshPoint.T</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Mesh_Compact">Compact</a></td><td>
Removes any unreferenced objects from arrays, reindexes as needed and shrinks arrays to minimum required size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_ComponentIndex">ComponentIndex</a></td><td>
If this piece of geometry is a component in something larger, like a BrepEdge in a Brep, then this function returns the component index.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ComputeAutoCreaseInformation">ComputeAutoCreaseInformation</a></td><td>
Do not use this method. Length: top.Mesh.Vertices.Count</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_ComputeThickness">ComputeThickness(IEnumerable(Mesh), Double)</a></td><td>
Compute thickness metrics for this mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_ComputeThickness_2">ComputeThickness(IEnumerable(Mesh), Double, CancellationToken)</a></td><td>
Compute thickness metrics for this mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_ComputeThickness_1">ComputeThickness(IEnumerable(Mesh), Double, Double, CancellationToken)</a></td><td>
Compute thickness metrics for this mesh.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_ConstructConstObject">ConstructConstObject</a></td><td>
Assigns a parent object and a subobject index to this.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_CopyFrom">CopyFrom</a></td><td>
Copies mesh values into this mesh from another mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateBooleanDifference">CreateBooleanDifference</a></td><td>
Computes the solid difference of two sets of Meshes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateBooleanIntersection">CreateBooleanIntersection</a></td><td>
Computes the solid intersection of two sets of meshes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateBooleanSplit">CreateBooleanSplit</a></td><td>
Splits a set of meshes with another set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateBooleanUnion">CreateBooleanUnion</a></td><td>
Computes the solid union of a set of meshes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateContourCurves">CreateContourCurves(Mesh, Plane)</a></td><td>
Constructs contour curves for a mesh, sectioned at a plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Mesh_CreateContourCurves_1">CreateContourCurves(Mesh, Point3d, Point3d, Double)</a></td><td>
Constructs contour curves for a mesh, sectioned along a linear axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromBox">CreateFromBox(BoundingBox, Int32, Int32, Int32)</a></td><td>
Constructs new mesh that matches a bounding box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromBox_1">CreateFromBox(Box, Int32, Int32, Int32)</a></td><td>
Constructs new mesh that matches an aligned box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromBox_2">CreateFromBox(IEnumerable(Point3d), Int32, Int32, Int32)</a></td><td>
Constructs new mesh from 8 corner points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromBrep">CreateFromBrep(Brep)</a></td><td>
Constructs a mesh from a brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromBrep_1">CreateFromBrep(Brep, MeshingParameters)</a></td><td>
Constructs a mesh from a brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromClosedPolyline">CreateFromClosedPolyline</a></td><td>
Attempts to create a Mesh that is a triangulation of a closed polyline.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromCone">CreateFromCone</a></td><td>
Constructs a mesh cone</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromCurvePipe">CreateFromCurvePipe</a></td><td>
Constructs a new mesh pipe from a curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromCylinder">CreateFromCylinder</a></td><td>
Constructs a mesh cylinder</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromLines">CreateFromLines</a></td><td>
Creates a mesh by analizing the edge structure that could result from the extraction of edges from an original mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromPlanarBoundary">CreateFromPlanarBoundary(Curve, MeshingParameters)</a></td><td> **Obsolete. **
Attempts to construct a mesh from a closed planar curve.RhinoMakePlanarMeshes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromPlanarBoundary_1">CreateFromPlanarBoundary(Curve, MeshingParameters, Double)</a></td><td>
Attempts to construct a mesh from a closed planar curve.RhinoMakePlanarMeshes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromPlane">CreateFromPlane</a></td><td>
Constructs a planar mesh grid.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromSphere">CreateFromSphere</a></td><td>
Constructs a mesh sphere.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateFromTessellation">CreateFromTessellation</a></td><td>
Attempts to create a mesh that is a triangulation of a list of points, projected on a plane, including its holes and fixed edges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_CreatePartitions">CreatePartitions</a></td><td>
In ancient times (or modern smartphone times), some rendering engines were only able to process small batches of triangles and the CreatePartitions() function was provided to partition the mesh into subsets of vertices and faces that those rendering engines could handle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateRefinedCatmullClarkMesh">CreateRefinedCatmullClarkMesh</a></td><td>
Instantiates a new mesh that represents a Catmull-Clark subdivision of the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Mesh_CreateRefinedLoopMesh">CreateRefinedLoopMesh</a></td><td>
Instantiates a new mesh that represents a Loop subdivision of the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_DestroyPartition">DestroyPartition</a></td><td>
Destroys mesh partition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_DestroyTopology">DestroyTopology</a></td><td>
Removes topology data, forcing all topology information to be recomputed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_DestroyTree">DestroyTree</a></td><td>
Destroys the mesh vertex access tree.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.

 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Duplicate">Duplicate</a></td><td>
Constructs a copy of this mesh. This is the same as <a href="M_Rhino_Geometry_Mesh_DuplicateMesh">DuplicateMesh()</a>.
 (Overrides <a href="M_Rhino_Geometry_GeometryBase_Duplicate">GeometryBase.Duplicate()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_DuplicateMesh">DuplicateMesh</a></td><td>
Constructs a copy of this mesh. This is the same as <a href="M_Rhino_Geometry_Mesh_Duplicate">Duplicate()</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_DuplicateShallow">DuplicateShallow</a></td><td>
Constructs a light copy of this object. By "light", it is meant that the same underlying data is used until something is done to attempt to change it. For example, you could have a shallow copy of a very heavy mesh object and the same underlying data will be used when doing things like inspecting the number of faces on the mesh. If you modify the location of one of the mesh vertices, the shallow copy will create a full duplicate of the underlying mesh data and the shallow copy will become a deep copy.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_EnsurePrivateCopy">EnsurePrivateCopy</a></td><td>
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_EvaluateMeshGeometry">EvaluateMeshGeometry</a></td><td>
If the mesh has SurfaceParameters, the surface is evaluated at these parameters and the mesh geometry is updated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ExplodeAtUnweldedEdges">ExplodeAtUnweldedEdges</a></td><td>
Explode the mesh into submeshes where a submesh is a collection of faces that are contained within a closed loop of "unwelded" edges. Unwelded edges are edges where the faces that share the edge have unique mesh vertexes (not mesh topology vertexes) at both ends of the edge.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ExtendSelectionByEdgeRidge">ExtendSelectionByEdgeRidge</a></td><td>
Suggests an extension of a selection set by using information related with topology and alignment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ExtendSelectionByFaceLoop">ExtendSelectionByFaceLoop</a></td><td>
Suggests an extension of a face selection set by using information related with topology and alignment.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize()</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_Finalize">Finalize()</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Flip">Flip</a></td><td>
Reverses the direction of the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox_3">GetBoundingBox(Boolean)</a></td><td>
Boundingbox solver. Gets the world axis aligned boundingbox for the geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox">GetBoundingBox(Plane)</a></td><td>
Aligned Boundingbox solver. Gets the plane aligned boundingbox.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox_2">GetBoundingBox(Transform)</a></td><td>
Aligned Boundingbox solver. Gets the world axis aligned boundingbox for the transformed geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetBoundingBox_1">GetBoundingBox(Plane, Box)</a></td><td>
Aligned Boundingbox solver. Gets the plane aligned boundingbox.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_GetCachedTextureCoordinates">GetCachedTextureCoordinates</a></td><td>
Call this method to get cached texture coordinates for a texture mapping with the specified Id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_GetNakedEdgePointStatus">GetNakedEdgePointStatus</a></td><td>
Returns an array of bool values equal in length to the number of vertices in this mesh. Each value corresponds to a mesh vertex and is set to true if the vertex is not completely surrounded by faces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Mesh_GetNakedEdges">GetNakedEdges</a></td><td>
Returns all edges of a mesh that are considered "naked" in the sense that the edge only has one face.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_GetNgonAndFacesCount">GetNgonAndFacesCount</a></td><td>
Retrieves the count of items that <a href="M_Rhino_Geometry_Mesh_GetNgonAndFacesEnumerable">GetNgonAndFacesEnumerable()</a> will provide.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_GetNgonAndFacesEnumerable">GetNgonAndFacesEnumerable</a></td><td>
Retrieves a complete enumerable, i.e., one that provides an iterator over every face that is present, no matter if defined as a triangle, a quad, or a strictly over-four-sided ngon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_GetObjectData">GetObjectData</a></td><td>
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_GetOutlines_1">GetOutlines(Plane)</a></td><td>
Constructs the outlines of a mesh projected against a plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_GetOutlines">GetOutlines(RhinoViewport)</a></td><td>
Constructs the outlines of a mesh. The projection information in the viewport is used to determine how the outlines are projected.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_GetPartition">GetPartition</a></td><td>
Retrieves a partition. See <a href="M_Rhino_Geometry_Mesh_CreatePartitions">CreatePartitions(Int32, Int32)</a> for details.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_GetUnsafeLock">GetUnsafeLock</a></td><td>
Allows to obtain unsafe pointers to the underlying unmanaged data structures of the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetUserString">GetUserString</a></td><td>
Gets user string from this geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_GetUserStrings">GetUserStrings</a></td><td>
Gets a copy of all (user key string, user value string) pairs attached to this geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_IsManifold">IsManifold</a></td><td>
Gets a value indicating whether or not the mesh is manifold. A manifold mesh does not have any edge that borders more than two faces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_IsPointInside">IsPointInside</a></td><td>
Determines if a point is inside a solid mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_IsValidWithLog">IsValidWithLog</a></td><td>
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

 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_NormalAt">NormalAt(MeshPoint)</a></td><td>
Evaluate a mesh normal at a set of barycentric coordinates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_NormalAt_1">NormalAt(Int32, Double, Double, Double, Double)</a></td><td>
Evaluate a mesh normal at a set of barycentric coordinates. Barycentric coordinates must be assigned in accordance with the rules as defined by MeshPoint.T.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Offset">Offset(Double)</a></td><td>
Makes a new mesh with vertices offset a distance in the opposite direction of the existing vertex normals. Same as Mesh.Offset(distance, false)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Offset_1">Offset(Double, Boolean)</a></td><td>
Makes a new mesh with vertices offset a distance in the opposite direction of the existing vertex normals. Optionally, based on the value of solidify, adds the input mesh and a ribbon of faces along any naked edges. If solidify is false it acts exactly as the Offset(distance) function.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_Mesh_OnSwitchToNonConst">OnSwitchToNonConst</a></td><td>
Performs some memory cleanup if necessary
 (Overrides <a href="M_Rhino_Geometry_GeometryBase_OnSwitchToNonConst">GeometryBase.OnSwitchToNonConst()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_PointAt">PointAt(MeshPoint)</a></td><td>
Evaluate a mesh at a set of barycentric coordinates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_PointAt_1">PointAt(Int32, Double, Double, Double, Double)</a></td><td>
Evaluates a mesh at a set of barycentric coordinates. Barycentric coordinates must be assigned in accordance with the rules as defined by MeshPoint.T.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_PullPointsToMesh">PullPointsToMesh</a></td><td>
Pulls a collection of points to a mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Reduce">Reduce(ReduceMeshParameters)</a></td><td>
Reduce polygon count</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Reduce_1">Reduce(Int32, Boolean, Int32, Boolean)</a></td><td>
Reduce polygon count</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Reduce_2">Reduce(Int32, Boolean, Int32, Boolean, CancellationToken, IProgress(Double), String)</a></td><td>
Reduce polygon count</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_ReleaseUnsafeLock">ReleaseUnsafeLock</a></td><td>
Updates the Mesh data with the information that was stored via the <a href="T_Rhino_Geometry_MeshUnsafeLock">MeshUnsafeLock</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Rotate">Rotate</a></td><td>
Rotates the object about the specified axis. A positive rotation angle results in a counter-clockwise rotation about the axis (right hand rule).
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Scale">Scale</a></td><td>
Scales the object by the specified factor. The scale is centered at the origin.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_SetCachedTextureCoordinates">SetCachedTextureCoordinates</a></td><td>
Set cached texture coordinates using the specified mapping.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_SetTextureCoordinates">SetTextureCoordinates</a></td><td>
Set texture coordinates using given mapping and applying given transform. Set lazy to false to generate texture coordinates right away.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_SetUserString">SetUserString</a></td><td>
Attach a user string (key,value combination) to this geometry.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_SolidOrientation">SolidOrientation</a></td><td>
Determines orientation of a "solid" mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Split">Split(Mesh)</a></td><td>
Split a mesh with another mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Split_2">Split(IEnumerable(Mesh))</a></td><td>
Split a mesh with a collection of meshes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Split_1">Split(Plane)</a></td><td>
Split a mesh by an infinite plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_SplitDisjointPieces">SplitDisjointPieces</a></td><td>
Splits up the mesh into its unconnected pieces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Transform">Transform</a></td><td>
Transforms the geometry. If the input Transform has a SimilarityType of OrientationReversing, you may want to consider flipping the transformed geometry after calling this function when it makes sense. For example, you may want to call Flip() on a Brep after transforming it.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Translate">Translate(Vector3d)</a></td><td>
Translates the object along the specified vector.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_GeometryBase_Translate_1">Translate(Double, Double, Double)</a></td><td>
Translates the object along the specified vector.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_UnifyNormals">UnifyNormals</a></td><td>
Attempts to fix inconsistencies in the directions of meshfaces for a mesh. This function does not modify the vertex normals, but rather rearranges the mesh face winding and face normals to make them all consistent. You may want to call Mesh.Normals.ComputeNormals() to recompute vertex normals after calling this functions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Unweld">Unweld</a></td><td>
Makes sure that faces sharing an edge and having a difference of normal greater than or equal to angleToleranceRadians have unique vertexes along that edge, adding vertices if necessary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Mesh_Volume">Volume</a></td><td>
Removes any unreferenced objects from arrays, reindexes as needed and shrinks arrays to minimum required size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_Weld">Weld</a></td><td>
Makes sure that faces sharing an edge and having a difference of normal greater than or equal to angleToleranceRadians share vertexes along that edge, vertex normals are averaged.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_WithDisplacement">WithDisplacement</a></td><td>
Constructs new mesh from the current one, with displacement applied to it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_WithEdgeSoftening">WithEdgeSoftening</a></td><td>
Constructs new mesh from the current one, with edge softening applied to it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Mesh_WithShutLining">WithShutLining</a></td><td>
Constructs new mesh from the current one, with shut lining applied to it.</td></tr></table>&nbsp;
<a href="#mesh-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
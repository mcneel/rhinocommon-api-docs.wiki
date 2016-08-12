# MeshFace Structure
 

Represents the values of the four indices of a mesh face quad. 
If the third and fourth values are the same, this face represents a triangle.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct MeshFace : IEquatable<MeshFace>, 
	IComparable<MeshFace>, IComparable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure MeshFace
	Implements IEquatable(Of MeshFace), IComparable(Of MeshFace), 
	IComparable
```

The MeshFace type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace__ctor">MeshFace(Int32, Int32, Int32)</a></td><td>
Constructs a new triangular Mesh face.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace__ctor_1">MeshFace(Int32, Int32, Int32, Int32)</a></td><td>
Constructs a new quadrangular Mesh face.</td></tr></table>&nbsp;
<a href="#meshface-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshFace_A">A</a></td><td>
Gets or sets the first corner index of the mesh face.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshFace_B">B</a></td><td>
Gets or sets the second corner index of the mesh face.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshFace_C">C</a></td><td>
Gets or sets the third corner index of the mesh face.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshFace_D">D</a></td><td>
Gets or sets the fourth corner index of the mesh face. If D equals C, the mesh face is considered to be a triangle rather than a quad.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshFace_IsQuad">IsQuad</a></td><td>
Gets a value indicating whether or not this mesh face is a quad. A mesh face is considered to be a triangle when C does not equal D, thus it is possible for an Invalid mesh face to also be a quad.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshFace_IsTriangle">IsTriangle</a></td><td>
Gets a value indicating whether or not this mesh face is a triangle. A mesh face is considered to be a triangle when C equals D, thus it is possible for an Invalid mesh face to also be a triangle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshFace_Item">Item</a></td><td>
Gets or sets the vertex index associated with an entry in this face.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_MeshFace_Unset">Unset</a></td><td>
Gets an Unset MeshFace. Unset faces have Int32.MinValue for all corner indices.</td></tr></table>&nbsp;
<a href="#meshface-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_CompareTo">CompareTo</a></td><td>
Compares this MeshFace with another MeshFace and returns a value of 1, 0, or -1, referring to dictionary order. 
Index evaluation priority is first A, then B, then C, then D.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals(Object)</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Equals_1">Equals(Object)</a></td><td>
Returns a value indicating whether the other object obj has precisely the same value as the current one.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Equals">Equals(MeshFace)</a></td><td>
Returns a value indicating whether the other mesh face has precisely the same value as the current one.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Flip">Flip</a></td><td>
Reverses the orientation of the face by swapping corners. The first corner is always maintained.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode()</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_GetHashCode">GetHashCode()</a></td><td>
Returns a runtime-stable hashcode for the current mesh face. You are not allowed to rely on persistance of this hashcode in serialization, but for each version of RhinoCommon, this hashcode will be the same for each mesh face.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_IsValid">IsValid()</a></td><td>
Gets a value indicating whether or not this mesh face is considered to be valid. Note that even valid mesh faces could potentially be invalid in the context of a specific Mesh, if one or more of the corner indices exceeds the number of vertices on the mesh. If you want to perform a complete validity check, use IsValid(int) instead.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_IsValid_2">IsValid(Int32)</a></td><td>
Gets a value indicating whether or not this mesh face is considered to be valid. Unlike the simple IsValid function, this function takes upper bound indices into account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_IsValid_1">IsValid(Point3d[])</a></td><td>
Gets a value indicating whether or not this mesh face is considered to be valid. Unlike the simple IsValid function, this function takes actual point locations into account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Repair">Repair</a></td><td>
Attempts to repair this mesh face by taking both face indexes and actual vertex locations into account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Set">Set(Int32, Int32, Int32)</a></td><td>
Sets all the corners for this face as a triangle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Set_1">Set(Int32, Int32, Int32, Int32)</a></td><td>
Sets all the corners for this face as a quad.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString()</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_ToString">ToString()</a></td><td>
Returns a string representation for this MeshFace. This is to provide a meaningful visualization of this structure and is subject to change in newer releases.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#meshface-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_MeshFace_op_Equality">Equality</a></td><td>
Determines whether two MeshFace structures have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_MeshFace_op_Inequality">Inequality</a></td><td>
Determines whether two MeshFace structures have different values.</td></tr></table>&nbsp;
<a href="#meshface-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
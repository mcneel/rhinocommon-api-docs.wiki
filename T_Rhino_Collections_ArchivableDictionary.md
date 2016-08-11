# ArchivableDictionary Class
 


Represents a dictionary class that can be attached to objects and can be serialized (saved) at necessity.

See remarks for layout.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Collections.ArchivableDictionary<br />
**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class ArchivableDictionary : ICloneable, 
	IDictionary<string, Object>, ICollection<KeyValuePair<string, Object>>, 
	IEnumerable<KeyValuePair<string, Object>>, IEnumerable
```

**VB**<br />
``` VB
Public Class ArchivableDictionary
	Implements ICloneable, IDictionary(Of String, Object), 
	ICollection(Of KeyValuePair(Of String, Object)), IEnumerable(Of KeyValuePair(Of String, Object)), 
	IEnumerable
```

The ArchivableDictionary type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary__ctor">ArchivableDictionary()</a></td><td>
Initializes an instance of a dictionary for writing to a 3dm archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary__ctor_2">ArchivableDictionary(Int32)</a></td><td>
Initializes an instance of a dictionary for writing to a 3dm archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary__ctor_1">ArchivableDictionary(UserData)</a></td><td>
Initializes an instance of a dictionary for writing to a 3dm archive</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary__ctor_3">ArchivableDictionary(Int32, String)</a></td><td>
Initializes an instance of a dictionary for writing to a 3dm archive.</td></tr></table>&nbsp;
<a href="#archivabledictionary-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_ArchivableDictionary_Count">Count</a></td><td>
Gets the number of key/value pairs contained in the dictionary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_ArchivableDictionary_Item">Item</a></td><td>
Gets the value associated with the specified key.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_ArchivableDictionary_Keys">Keys</a></td><td>
Gets all entry names or keys.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_ArchivableDictionary_Name">Name</a></td><td>
Gets or sets the name string of this ArchivableDictionary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_ArchivableDictionary_ParentUserData">ParentUserData</a></td><td>
If this dictionary is part of userdata (or is a UserDictionary), then this is the parent user data. null if this dictionary is not part of userdata</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_ArchivableDictionary_Values">Values</a></td><td>
Gets all values in this dictionary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_ArchivableDictionary_Version">Version</a></td><td>
Gets or sets the version of this ArchivableDictionary.</td></tr></table>&nbsp;
<a href="#archivabledictionary-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_AddContentsFrom">AddContentsFrom</a></td><td>
Add the contents from the source dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Clear">Clear</a></td><td>
Removes all keys and values from the dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Clone">Clone</a></td><td>
Constructs a deep copy of this object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_ContainsKey">ContainsKey</a></td><td>
Determines whether the dictionary contains the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetBool">GetBool(String)</a></td><td>
Get value as bool, will only succeed if value was created using Set(string key, bool value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetBool_1">GetBool(String, Boolean)</a></td><td>
Get value as bool, will return defaultValue unless value was created using Set(string key, bool value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetBytes">GetBytes(String)</a></td><td>
Get value as byte[], will only succeed if value was created using Set(string key, byte[] value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetBytes_1">GetBytes(String, Byte[])</a></td><td>
Get value as byte[], will return defaultValue unless value was created using Set(string key, byte[] value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetDictionary">GetDictionary(String)</a></td><td>
Get value as ArchivableDictionary, will only succeed if value was created using Set(string key, ArchivableDictionary value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetDictionary_1">GetDictionary(String, ArchivableDictionary)</a></td><td>
Get value as ArchivableDictionary, will return defaultValue unless value was created using Set(string key, ArchivableDictionary value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetDouble">GetDouble(String)</a></td><td>
Get value as double, will only succeed if value was created using Set(string key, double value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetDouble_1">GetDouble(String, Double)</a></td><td>
Get value as double, will only succeed if value was created using Set(string key, double value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetEnumerator">GetEnumerator</a></td><td>
Gets the enumerator of this dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetEnumValue__1">GetEnumValue(T)()</a></td><td>
Get an enum value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetEnumValue__1_1">GetEnumValue(T)(String)</a></td><td>
Get an enum value from the dictionary using a custom key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetFloat">GetFloat(String)</a></td><td>
Get value as float, will only succeed if value was created using Set(string key, float value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetFloat_1">GetFloat(String, Single)</a></td><td>
Get value as float, will return defaultValue unless value was created using Set(string key, float value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetGuid">GetGuid(String)</a></td><td>
Get value as Guid, will only succeed if value was created using Set(string key, Guid value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetGuid_1">GetGuid(String, Guid)</a></td><td>
Get value as Guid, will return defaultValue unless value was created using Set(string key, Guid value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Getint">Getint</a></td><td>
Get value as int, will return defaultValue unless value was created using Set(string key, int value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetInteger">GetInteger(String)</a></td><td>
Get value as int, will only succeed if value was created using Set(string key, int value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetInteger_1">GetInteger(String, Int32)</a></td><td>
Get value as int, will return defaultValue unless value was created using Set(string key, int value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetPoint3d">GetPoint3d(String)</a></td><td>
Get value as Point3d, will only succeed if value was created using Set(string key, Point3d value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetPoint3d_1">GetPoint3d(String, Point3d)</a></td><td>
Get value as Point3d, will return defaultValue unless value was created using Set(string key, Point3d value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetPoint3f">GetPoint3f(String)</a></td><td>
Get value as Point3f, will only succeed if value was created using Set(string key, Point3f value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetPoint3f_1">GetPoint3f(String, Point3f)</a></td><td>
Get value as Point3f, will return defaultValue unless value was created using Set(string key, Point3f value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetString">GetString(String)</a></td><td>
Get value as string, will only succeed if value was created using Set(string key, string value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetString_1">GetString(String, String)</a></td><td>
Get value as string, will return defaultValue unless value was created using Set(string key, string value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetVector3d">GetVector3d(String)</a></td><td>
Get value as Vector3d, will only succeed if value was created using Set(string key, Vector3d value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_GetVector3d_1">GetVector3d(String, Vector3d)</a></td><td>
Get value as Vector3d, will return defaultValue unless value was created using Set(string key, Vector3d value)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Remove">Remove</a></td><td>
Removes the value with the specified key from the dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_RemoveEnumValue__1">RemoveEnumValue(T)</a></td><td>
Remmove an enum value from the dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_ReplaceContentsWith">ReplaceContentsWith</a></td><td>
Replace the contents of the dictionary with that of the given source dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set">Set(String, ArchivableDictionary)</a></td><td>
Sets another ArchivableDictionary as entry in this dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_1">Set(String, ObjRef)</a></td><td>
Sets a <a href="T_Rhino_DocObjects_ObjRef">ObjRef</a></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_2">Set(String, BoundingBox)</a></td><td>
Sets a <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_3">Set(String, GeometryBase)</a></td><td>
Sets any class deriving from the <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a> base class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_4">Set(String, Interval)</a></td><td>
Sets an <a href="T_Rhino_Geometry_Interval">Interval</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_5">Set(String, Line)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Line">Line</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_6">Set(String, MeshingParameters)</a></td><td>
Sets a <a href="T_Rhino_Geometry_MeshingParameters">MeshingParameters</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_7">Set(String, Plane)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Plane">Plane</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_8">Set(String, Point2d)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Point2d">Point2d</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_9">Set(String, Point3d)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Point3d">Point3d</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_10">Set(String, Point3f)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Point3f">Point3f</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_11">Set(String, Point4d)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Point4d">Point4d</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_12">Set(String, Ray3d)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Ray3d">Ray3d</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_13">Set(String, Transform)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Transform">Transform</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_14">Set(String, Vector2d)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Vector2d">Vector2d</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_15">Set(String, Vector3d)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Vector3d">Vector3d</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_16">Set(String, Vector3f)</a></td><td>
Sets a <a href="T_Rhino_Geometry_Vector3f">Vector3f</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_17">Set(String, Boolean)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_18">Set(String, Byte)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_19">Set(String, IEnumerable(ObjRef))</a></td><td>
Sets an array of <a href="T_Rhino_DocObjects_ObjRef">ObjRef</a></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_20">Set(String, IEnumerable(Boolean))</a></td><td>
Sets a list, an array or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_21">Set(String, IEnumerable(Byte))</a></td><td>
Sets a list, an array or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_22">Set(String, IEnumerable(Double))</a></td><td>
Sets a list, an array or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_23">Set(String, IEnumerable(Guid))</a></td><td>
Sets a list, an array or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_24">Set(String, IEnumerable(Int16))</a></td><td>
Sets a list, an array or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_25">Set(String, IEnumerable(Int32))</a></td><td>
Sets a list, an array or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_26">Set(String, IEnumerable(SByte))</a></td><td>
Sets a list, an array or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_27">Set(String, IEnumerable(Single))</a></td><td>
Sets a list, an array or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_28">Set(String, IEnumerable(String))</a></td><td>
Sets a list, an array or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_29">Set(String, Double)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_30">Set(String, Color)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_31">Set(String, Font)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/hcb9kaf8" target="_blank">Font</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_32">Set(String, Point)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/bk9hwzbw" target="_blank">Point</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_33">Set(String, PointF)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/ckys1c1e" target="_blank">PointF</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_34">Set(String, Rectangle)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_35">Set(String, RectangleF)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/kwafa1d7" target="_blank">RectangleF</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_36">Set(String, Size)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">Size</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_37">Set(String, SizeF)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/sd1tsk45" target="_blank">SizeF</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_38">Set(String, Guid)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_39">Set(String, Int16)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_40">Set(String, Int32)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_41">Set(String, Int64)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_42">Set(String, SByte)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_43">Set(String, Single)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_44">Set(String, String)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_45">Set(String, UInt16)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_Set_46">Set(String, UInt32)</a></td><td>
Sets a <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_SetEnumValue__1_1">SetEnumValue(T)(T)</a></td><td>
Set an enum value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_SetEnumValue__1">SetEnumValue(T)(String, T)</a></td><td>
Set an enum value in the dictionary with a custom key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetBool">TryGetBool</a></td><td>
Get value as bool, will only succeed if value was created using Set(string key, bool value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetBytes">TryGetBytes</a></td><td>
Get value as byte[], will only succeed if value was created using Set(string key, byte[] value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetDictionary">TryGetDictionary</a></td><td>
Get value as ArchivableDictionary, will only succeed if value was created using Set(string key, ArchivableDictionary value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetDouble">TryGetDouble</a></td><td>
Get value as double, will only succeed if value was created using Set(string key, double value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetEnumValue__1">TryGetEnumValue(T)</a></td><td>
Attempt to get an enum value from the dictionary using a custom key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetFloat">TryGetFloat</a></td><td>
Get value as float, will only succeed if value was created using Set(string key, float value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetGuid">TryGetGuid</a></td><td>
Get value as Guid, will only succeed if value was created using Set(string key, Guid value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetInteger">TryGetInteger</a></td><td>
Get value as int, will only succeed if value was created using Set(string key, int value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetPoint3d">TryGetPoint3d</a></td><td>
Get value as Point3d, will only succeed if value was created using Set(string key, Point3d value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetPoint3f">TryGetPoint3f</a></td><td>
Get value as Point3f, will only succeed if value was created using Set(string key, Point3f value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetString">TryGetString</a></td><td>
Get value as string, will only succeed if value was created using Set(string key, string value)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetValue">TryGetValue</a></td><td>
Gets the value associated with the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_ArchivableDictionary_TryGetVector3d">TryGetVector3d</a></td><td>
Get value as Vector3d, will only succeed if value was created using Set(string key, Vector3d value)</td></tr></table>&nbsp;
<a href="#archivabledictionary-class">Back to Top</a>

## Remarks

This is the layout of this object:

.

BEGINCHUNK (TCODE_ANONYMOUS_CHUNK)

|- version (int)

|- entry count (int)

for entry count entries

|- BEGINCHUNK (TCODE_ANONYMOUS_CHUNK)

|- key (string)

|- entry contents

|- ENDCHUNK (TCODE_ANONYMOUS_CHUNK)

ENDCHUNK (TCODE_ANONYMOUS_CHUNK)


## See Also


#### Reference
<a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />
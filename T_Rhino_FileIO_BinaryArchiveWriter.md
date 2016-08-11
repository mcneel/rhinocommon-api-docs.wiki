# BinaryArchiveWriter Class
 

Represents an entity that is able to write data to an archive.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.FileIO.BinaryArchiveWriter<br />
**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class BinaryArchiveWriter
```

**VB**<br />
``` VB
Public Class BinaryArchiveWriter
```

The BinaryArchiveWriter type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_BinaryArchiveWriter_Archive3dmVersion">Archive3dmVersion</a></td><td>
If a 3dm archive is being read or written, then this is the version of the 3dm archive format (1, 2, 3, 4 or 5). 0 a 3dm archive is not being read/written 1 a version 1 3dm archive is being read/written 2 a version 2 3dm archive is being read/written 3 a version 3 3dm archive is being read/written 4 a version 4 3dm archive is being read/written 5 an old version 5 3dm archive is being read 50 a version 5 3dm archive is being read/written.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_BinaryArchiveWriter_WriteErrorOccured">WriteErrorOccured</a></td><td>
Gets or sets whether an error occurred.</td></tr></table>&nbsp;
<a href="#binaryarchivewriter-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_BeginWrite3dmChunk_1">BeginWrite3dmChunk(UInt32, Int64)</a></td><td>
Begins writing a chunk</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_BeginWrite3dmChunk">BeginWrite3dmChunk(UInt32, Int32, Int32)</a></td><td>
Begins writing a chunk</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_EnableCRCCalculation">EnableCRCCalculation</a></td><td>
Expert user function to control CRC calculation while reading and writing. Typically this is used when seeking around and reading/writing information in non-serial order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_EndWrite3dmChunk">EndWrite3dmChunk</a></td><td>
updates length in chunk header</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_Write3dmChunkVersion">Write3dmChunkVersion</a></td><td>
A chunk version is a single byte that encodes a major.minor version number. Useful when creating I/O code for 3dm chunks that may change in the future. Increment the minor version number if new information is added to the end of the chunk. Increment the major version if the format of the chunk changes in some other way.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteBool">WriteBool</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteBoolArray">WriteBoolArray</a></td><td>
Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> to the archive. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteBoundingBox">WriteBoundingBox</a></td><td>
Writes a <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteByte">WriteByte</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteByteArray">WriteByteArray</a></td><td>
Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> to the archive. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteColor">WriteColor</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteCompressedBuffer">WriteCompressedBuffer</a></td><td>
Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> to the archive as a compressed buffer. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteDictionary">WriteDictionary</a></td><td>
Delivers the complete content of a dictionary to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteDouble">WriteDouble</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteDoubleArray">WriteDoubleArray</a></td><td>
Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> to the archive. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteFont">WriteFont</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/hcb9kaf8" target="_blank">Font</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteGeometry">WriteGeometry</a></td><td>
Writes a <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteGuid">WriteGuid</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteGuidArray">WriteGuidArray</a></td><td>
Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> to the archive. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteInt">WriteInt</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteInt64">WriteInt64</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteIntArray">WriteIntArray</a></td><td>
Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> to the archive. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteInterval">WriteInterval</a></td><td>
Writes a <a href="T_Rhino_Geometry_Interval">Interval</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteLine">WriteLine</a></td><td>
Writes a <a href="T_Rhino_Geometry_Line">Line</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteMeshingParameters">WriteMeshingParameters</a></td><td>
Writes a <a href="T_Rhino_Geometry_MeshingParameters">MeshingParameters</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteObjRef">WriteObjRef</a></td><td>
Writes a <a href="T_Rhino_DocObjects_ObjRef">ObjRef</a> to the archive</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteObjRefArray">WriteObjRefArray</a></td><td>
Writes a list, an array, or any enumerable of <a href="T_Rhino_DocObjects_ObjRef">ObjRef</a> to the archive. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WritePlane">WritePlane</a></td><td>
Writes a <a href="T_Rhino_Geometry_Plane">Plane</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WritePoint">WritePoint</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/bk9hwzbw" target="_blank">Point</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WritePoint2d">WritePoint2d</a></td><td>
Writes a <a href="T_Rhino_Geometry_Point2d">Point2d</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WritePoint3d">WritePoint3d</a></td><td>
Writes a <a href="T_Rhino_Geometry_Point3d">Point3d</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WritePoint3f">WritePoint3f</a></td><td>
Writes a <a href="T_Rhino_Geometry_Point3f">Point3f</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WritePoint4d">WritePoint4d</a></td><td>
Writes a <a href="T_Rhino_Geometry_Point4d">Point4d</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WritePointF">WritePointF</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/ckys1c1e" target="_blank">PointF</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteRay3d">WriteRay3d</a></td><td>
Writes a <a href="T_Rhino_Geometry_Ray3d">Ray3d</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteRectangle">WriteRectangle</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteRectangleF">WriteRectangleF</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/kwafa1d7" target="_blank">RectangleF</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteSByte">WriteSByte</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteSByteArray">WriteSByteArray</a></td><td>
Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a> to the archive. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteShort">WriteShort</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteShortArray">WriteShortArray</a></td><td>
Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a> to the archive. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteSingle">WriteSingle</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteSingleArray">WriteSingleArray</a></td><td>
Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a> to the archive. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteSize">WriteSize</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">Size</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteSizeF">WriteSizeF</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/sd1tsk45" target="_blank">SizeF</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteString">WriteString</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteStringArray">WriteStringArray</a></td><td>
Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> to the archive. 
The return will always be an array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteTransform">WriteTransform</a></td><td>
Writes a <a href="T_Rhino_Geometry_Transform">Transform</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteUInt">WriteUInt</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteUShort">WriteUShort</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteUtf8String">WriteUtf8String</a></td><td>
Writes a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteVector2d">WriteVector2d</a></td><td>
Writes a <a href="T_Rhino_Geometry_Vector2d">Vector2d</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteVector3d">WriteVector3d</a></td><td>
Writes a <a href="T_Rhino_Geometry_Vector3d">Vector3d</a> value to the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveWriter_WriteVector3f">WriteVector3f</a></td><td>
Writes a <a href="T_Rhino_Geometry_Vector3f">Vector3f</a> value to the archive.</td></tr></table>&nbsp;
<a href="#binaryarchivewriter-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />
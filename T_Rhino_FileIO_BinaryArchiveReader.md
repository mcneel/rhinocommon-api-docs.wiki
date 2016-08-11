# BinaryArchiveReader Class
 

Represents an entity that is capable of reading a binary archive and instantiating strongly-typed objects.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.FileIO.BinaryArchiveReader<br />
**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class BinaryArchiveReader
```

**VB**<br />
``` VB
Public Class BinaryArchiveReader
```

The BinaryArchiveReader type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_BinaryArchiveReader_Archive3dmVersion">Archive3dmVersion</a></td><td>
If a 3dm archive is being read or written, then this is the version of the 3dm archive format (1, 2, 3, 4 or 5). 0 a 3dm archive is not being read/written 1 a version 1 3dm archive is being read/written 2 a version 2 3dm archive is being read/written 3 a version 3 3dm archive is being read/written 4 a version 4 3dm archive is being read/written 5 an old version 5 3dm archive is being read 50 a version 5 3dm archive is being read/written.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_BinaryArchiveReader_CurrentPosition">CurrentPosition</a></td><td>
current offset (in bytes) into archive ( like ftell() )</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_BinaryArchiveReader_ReadErrorOccured">ReadErrorOccured</a></td><td>
Gets or sets whether en error occurred during reading.</td></tr></table>&nbsp;
<a href="#binaryarchivereader-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_AtEnd">AtEnd</a></td><td>
true if at end of a file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_BeginRead3dmChunk_1">BeginRead3dmChunk(UInt32, Int64)</a></td><td>
Begins reading a chunk that must be in the archive at this location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_BeginRead3dmChunk">BeginRead3dmChunk(UInt32, Int32, Int32)</a></td><td>
Begins reading a chunk that must be in the archive at this location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_Dump3dmChunk">Dump3dmChunk</a></td><td>
Fnction for studying contents of a file. The primary use is as an aid to help dig through files that have been damaged (bad disks, transmission errors, etc.) If an error is found, a line that begins with the word "ERROR" is printed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_EnableCRCCalculation">EnableCRCCalculation</a></td><td>
Expert user function to control CRC calculation while reading and writing. Typically this is used when seeking around and reading/writing information in non-serial order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_EndRead3dmChunk">EndRead3dmChunk</a></td><td>
Calling this will skip rest of stuff in chunk if it was only partially read.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_Read3dmChunkVersion">Read3dmChunkVersion</a></td><td>
A chunk version is a single byte that encodes a major.minor version number. Useful when creating I/O code for 3dm chunks that may change in the future. Increment the minor version number if new information is added to the end of the chunk. Increment the major version if the format of the chunk changes in some other way.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_Read3dmStartSection">Read3dmStartSection</a></td><td></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadBool">ReadBool</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadBoolArray">ReadBoolArray</a></td><td>
Reads an array of <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> from the archive. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadBoundingBox">ReadBoundingBox</a></td><td>
Reads a <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadByte">ReadByte</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadByteArray">ReadByteArray</a></td><td>
Reads an array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> from the archive. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadColor">ReadColor</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadCompressedBuffer">ReadCompressedBuffer</a></td><td>
Reads an array of compressed <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> information from the archive and uncompresses it. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadDictionary">ReadDictionary</a></td><td>
Reads a complete <a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadDouble">ReadDouble</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadDoubleArray">ReadDoubleArray</a></td><td>
Reads an array of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> from the archive. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadFont">ReadFont</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/hcb9kaf8" target="_blank">Font</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadGeometry">ReadGeometry</a></td><td>
Reads a <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>-derived object from the archive. 
The <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a> class is abstract.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadGuid">ReadGuid</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadGuidArray">ReadGuidArray</a></td><td>
Reads an array of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> from the archive. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadInt">ReadInt</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadInt64">ReadInt64</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadIntArray">ReadIntArray</a></td><td>
Reads an array of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> from the archive. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadInterval">ReadInterval</a></td><td>
Reads a <a href="T_Rhino_Geometry_Interval">Interval</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadLine">ReadLine</a></td><td>
Reads a <a href="T_Rhino_Geometry_Line">Line</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadMeshingParameters">ReadMeshingParameters</a></td><td>
Reads a <a href="T_Rhino_Geometry_MeshingParameters">MeshingParameters</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadObjRef">ReadObjRef</a></td><td>
Reads a <a href="T_Rhino_DocObjects_ObjRef">ObjRef</a> from the archive</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadObjRefArray">ReadObjRefArray</a></td><td>
Reads an array of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> from the archive. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadPlane">ReadPlane</a></td><td>
Reads a <a href="T_Rhino_Geometry_Plane">Plane</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadPoint">ReadPoint</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/bk9hwzbw" target="_blank">Point</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadPoint2d">ReadPoint2d</a></td><td>
Reads a <a href="T_Rhino_Geometry_Point2d">Point2d</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadPoint3d">ReadPoint3d</a></td><td>
Reads a <a href="T_Rhino_Geometry_Point3d">Point3d</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadPoint3f">ReadPoint3f</a></td><td>
Reads a <a href="T_Rhino_Geometry_Point3f">Point3f</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadPoint4d">ReadPoint4d</a></td><td>
Reads a <a href="T_Rhino_Geometry_Point4d">Point4d</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadPointF">ReadPointF</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/ckys1c1e" target="_blank">PointF</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadRay3d">ReadRay3d</a></td><td>
Reads a <a href="T_Rhino_Geometry_Ray3d">Ray3d</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadRectangle">ReadRectangle</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadRectangleF">ReadRectangleF</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/kwafa1d7" target="_blank">RectangleF</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadSByte">ReadSByte</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadSByteArray">ReadSByteArray</a></td><td>
Reads an array of <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a> from the archive. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadShort">ReadShort</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadShortArray">ReadShortArray</a></td><td>
Reads an array of <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a> from the archive. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadSingle">ReadSingle</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadSingleArray">ReadSingleArray</a></td><td>
Reads an array of <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a> from the archive. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadSize">ReadSize</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">Size</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadSizeF">ReadSizeF</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/sd1tsk45" target="_blank">SizeF</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadString">ReadString</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadStringArray">ReadStringArray</a></td><td>
Reads an array of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> from the archive. 
An array is returned even if the input was another enumerable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadTransform">ReadTransform</a></td><td>
Reads a <a href="T_Rhino_Geometry_Transform">Transform</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadUInt">ReadUInt</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadUShort">ReadUShort</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadUtf8String">ReadUtf8String</a></td><td>
Reads a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadVector2d">ReadVector2d</a></td><td>
Reads a <a href="T_Rhino_Geometry_Vector2d">Vector2d</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadVector3d">ReadVector3d</a></td><td>
Reads a <a href="T_Rhino_Geometry_Vector3d">Vector3d</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_ReadVector3f">ReadVector3f</a></td><td>
Reads a <a href="T_Rhino_Geometry_Vector3f">Vector3f</a> from the archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_SeekFromCurrentPosition">SeekFromCurrentPosition(Int64)</a></td><td>
seek from current position ( like fseek( ,SEEK_CUR) )</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_SeekFromCurrentPosition_1">SeekFromCurrentPosition(UInt64, Boolean)</a></td><td>
seek from current position ( like fseek( ,SEEK_CUR) )</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_BinaryArchiveReader_SeekFromStart">SeekFromStart</a></td><td>
seek from start position ( like fseek( ,SEEK_SET) )</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#binaryarchivereader-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />
# Rhino.FileIO Namespace
 

\[Missing <summary> documentation for "N:Rhino.FileIO"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_BinaryArchiveException">BinaryArchiveException</a></td><td>
Thrown by BinaryArchiveReader and BinaryArchiveWriter classes when an IO error has occured.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_BinaryArchiveFile">BinaryArchiveFile</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_BinaryArchiveReader">BinaryArchiveReader</a></td><td>
Represents an entity that is capable of reading a binary archive and instantiating strongly-typed objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_BinaryArchiveWriter">BinaryArchiveWriter</a></td><td>
Represents an entity that is able to write data to an archive.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_File3dm">File3dm</a></td><td>
Represents a 3dm file, which is stored using the OpenNURBS file standard. 
The 3dm format is the main Rhinoceros storage format.

Visit http://www.opennurbs.com/ for more details.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_File3dmHistoryRecordTable">File3dmHistoryRecordTable</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_File3dmNotes">File3dmNotes</a></td><td>
Represents the notes information stored in a 3dm file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_File3dmObject">File3dmObject</a></td><td>
Used to store geometry table object definition and attributes in a File3dm.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable</a></td><td>
Represents a simple object table for a file that is open externally. 
This class mimics Rhino.DocObjects.Tables.ObjectTable while providing external eccess to the file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_File3dmPlugInData">File3dmPlugInData</a></td><td>
Custom data in the file supplied by a plug-in</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_File3dmPlugInDataTable">File3dmPlugInDataTable</a></td><td>
Table of custom data provided by plug-ins</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_File3dmSettings">File3dmSettings</a></td><td>
Contains settings used within the whole 3dm file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_File3dmTypeCodes">File3dmTypeCodes</a></td><td>
Typecode format 4 bytes long 
```
x xxxxxxxxxxxxxxx,x xxx xxxx xxxx x x xx
| |               | |               | |  |
|        |        |                 |
|        |        |         |       +---  "stuff" bit
|        |        |         |
|        |        |         +-- specific codes
|        |        |
|        |        +-- RESERVED - DO NOT USE (should be 0) (will be used to control CRC on/off)
|        |
|        +-- category:_000 0000 0000 0001  Legacy geometry    TCODE_LEGACY_GEOMETRY
|                     _000 0000 0000 0010  openNURBS object   TCODE_OPENNURBS_OBJECT
|                     _000 0000 0000 0100  -- RESERVED - DO NOT USE (should be 0 in any typecode) -- 
|                     _000 0000 0000 1000  -- RESERVED - DO NOT USE (should be 0 in any typecode) --                     
|                     _000 0000 0001 0000  Geometry           TCODE_GEOMETRY
|                     _000 0000 0010 0000  Annotation
|                     _000 0000 0100 0000  Display Attributes TCODE_DISPLAY
|                     _000 0000 1000 0000  Rendering          TCODE_RENDER     
|                     _000 0001 0000 0000                         
|                     _000 0010 0000 0000  Interface          TCODE_INTERFACE 
|                     _000 0100 0000 0000  -- RESERVED - DO NOT USE (should be 0 in any typecode) --
|                     _000 1000 0000 0000  Tolerances         TCODE_TOLERANCE
|                     _001 0000 0000 0000  Tables             TCODE_TABLE    
|                     _010 0000 0000 0000  Table record       TCODE_TABLEREC
|                     _100 0000 0000 0000  User information   TCODE_USER
| 
+-- format: 0 - data size in header  - data block follows    TCODE_SHORT
            1 - data in header - no data block follows
```</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_File3dmWriteOptions">File3dmWriteOptions</a></td><td>
Options used by File3dm.Write</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_FileReadOptions">FileReadOptions</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_FileType">FileType</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_FileWriteOptions">FileWriteOptions</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_SerializationOptions">SerializationOptions</a></td><td>
Contains options for serializing -or storing- data, such as Rhino version and user data.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_FileIO_TextLog">TextLog</a></td><td>
Used for collecting text data</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_FileIO_BinaryArchiveMode">BinaryArchiveMode</a></td><td /></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_FileIO_File3dm_ObjectTypeFilter">File3dm.ObjectTypeFilter</a></td><td></td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_FileIO_File3dm_TableTypeFilter">File3dm.TableTypeFilter</a></td><td></td></tr></table>&nbsp;

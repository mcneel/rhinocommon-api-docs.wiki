# Rhino.Runtime.InteropWrappers Namespace
 

\[Missing <summary> documentation for "N:Rhino.Runtime.InteropWrappers"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_ClassArrayObjRef">ClassArrayObjRef</a></td><td>
Represents a wrapper to an unmanaged "array" (list) of CRhinoObjRef instances. 
Wrapper for a C++ ON_ClassArray of CRhinoObjRef</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_ClassArrayOnObjRef">ClassArrayOnObjRef</a></td><td>
Represents a wrapper to an unmanaged "array" (list) of ON_ObjRef instances. 
Wrapper for a C++ ON_ClassArray of ON_ObjRef</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_ClassArrayString">ClassArrayString</a></td><td>
Wrapper for a C++ ON_ClassArray<ON_wString> If you are not writing C++ code then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayBrepPointer">SimpleArrayBrepPointer</a></td><td>
Wrapper for a C++ ON_SimpleArray<ON_Brep*> or ON_SimpleArray<const ON_Brep*> If you are not writing C++ code then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayCurvePointer">SimpleArrayCurvePointer</a></td><td>
Wrapper for a C++ ON_SimpleArray of ON_Curve* or const ON_Curve*. If you are not writing C++ code, then you can ignore this class.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayDouble">SimpleArrayDouble</a></td><td>
Wrapper for ON_SimpleArray<double>. If you are not writing C++ code, then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayGeometryPointer">SimpleArrayGeometryPointer</a></td><td>
Wrapper for a C++ ON_SimpleArray<ON_Geometry*>* or ON_SimpleArray<const ON_Geometry*>. If you are not writing C++ code, then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayGuid">SimpleArrayGuid</a></td><td>
Wrapper for ON_SimpleArray<ON_UUID>. If you are not writing C++ code then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayInt">SimpleArrayInt</a></td><td>
Wrapper for ON_SimpleArray<int>. If you are not writing C++ code then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayInterval">SimpleArrayInterval</a></td><td>
Wrapper for ON_SimpleArray<ON_Interval>. If you are not writing C++ code then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayLine">SimpleArrayLine</a></td><td>
Wrapper for ON_SimpleArray<ON_Line>. If you are not writing C++ code then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayMeshPointer">SimpleArrayMeshPointer</a></td><td>
Represents a wrapper to an unmanaged array of mesh pointers. 
Wrapper for a C++ ON_SimpleArray of ON_Mesh* or const ON_Mesh*. If you are not writing C++ code then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayPoint2d">SimpleArrayPoint2d</a></td><td>
ON_SimpleArray<ON_2dPoint> class wrapper. If you are not writing C++ code then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayPoint3d">SimpleArrayPoint3d</a></td><td>
ON_SimpleArray<ON_3dPoint>, ON_3dPointArray, ON_PolyLine all have the same size This class wraps all of these C++ versions. If you are not writing C++ code then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_SimpleArraySurfacePointer">SimpleArraySurfacePointer</a></td><td>
Wrapper for a C++ ON_SimpleArray of ON_Surface* or const ON_Surface*. If you are not writing C++ code then this class is not for you.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_StringHolder">StringHolder</a></td><td>
This class is used to pass strings back and forth between managed and unmanaged code. This should not be be needed by plug-ins. 
If you are just dealing with an ON_wString*, use <a href="T_Rhino_Runtime_InteropWrappers_StringWrapper">StringWrapper</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_InteropWrappers_StringWrapper">StringWrapper</a></td><td>
Represents a wrapper to an unmanaged OpenNurbs string. 
Wraps a C++ ON_wString*.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Rhino_Runtime_InteropWrappers_MeshPointDataStruct">MeshPointDataStruct</a></td><td>
This is only needed when passing values to the Rhino C++ core, ignore for .NET plug-ins.</td></tr></table>&nbsp;

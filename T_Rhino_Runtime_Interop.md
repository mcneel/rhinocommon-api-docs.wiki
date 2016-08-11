# Interop Class
 

Contains static methods to marshal objects between RhinoCommon and legacy Rhino_DotNet or C++.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Runtime.Interop<br />
**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class Interop
```

**VB**<br />
``` VB
Public NotInheritable Class Interop
```

The Interop type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_CreateFromNativePointer">CreateFromNativePointer</a></td><td>
Constructs a RhinoCommon Geometry class from a given ON_Geomety*. The ON_Geometry* must be declared on the heap and its lifetime becomes controlled by RhinoCommon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_FileWriteOptionsConstPointer">FileWriteOptionsConstPointer</a></td><td>
Returns the underlying const CRhinoFileWriteOptions* for a Rhino.FileIO.FileWriteOptions object. You should only be interested in using this function if you are writing C++ code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_FromOnBrep">FromOnBrep</a></td><td>
Copies a Rhino_DotNet brep to a RhinoCommon brep class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_FromOnCurve">FromOnCurve</a></td><td>
Copies a Rhino_DotNet curve to a RhinoCommon curve class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_FromOnMesh">FromOnMesh</a></td><td>
Copies a Rhino_DotNet mesh to a RhinoCommon mesh class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_FromOnSurface">FromOnSurface</a></td><td>
Copies a Rhino_DotNet surface to a RhinoCommon Surface class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_NativeGeometryConstPointer">NativeGeometryConstPointer</a></td><td>
Returns the underlying const ON_Geometry* for a RhinoCommon class. You should only be interested in using this function if you are writing C++ code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_NativeGeometryNonConstPointer">NativeGeometryNonConstPointer</a></td><td>
Returns the underlying non-const ON_Geometry* for a RhinoCommon class. You should only be interested in using this function if you are writing C++ code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_NativeNonConstPointer">NativeNonConstPointer</a></td><td>
Get ON_Viewport* from a ViewportInfo instance</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_NativeRhinoDocPointer">NativeRhinoDocPointer</a></td><td>
Gets the C++ CRhinoDoc* for a given RhinoCommon RhinoDoc class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_PlugInPointer">PlugInPointer</a></td><td>
Gets a C++ plug-in pointer for a given RhinoCommon plug-in. 
This is a Rhino SDK function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_RhinoObjectConstPointer">RhinoObjectConstPointer</a></td><td>
Returns the underlying const CRhinoObject* for a RhinoCommon class. You should only be interested in using this function if you are writing C++ code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_RhinoObjectFromPointer">RhinoObjectFromPointer</a></td><td>
Constructs a RhinoCommon Rhino object from an unmanaged C++ RhinoObject pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_ToIRhinoViewport">ToIRhinoViewport</a></td><td>
Convert a Rhino.Display.Viewport to an RMA.Rhino.IRhinoViewport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_ToOnBrep">ToOnBrep</a></td><td>
Constructs a Rhino_DotNet OnBrep that is a copy of a given brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_ToOnCurve">ToOnCurve</a></td><td>
Constructs a Rhino_DotNet OnCurve that is a copy of a given curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_ToOnMesh">ToOnMesh</a></td><td>
Constructs a Rhino_DotNet OnMesh that is a copy of a given mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_ToOnSurface">ToOnSurface</a></td><td>
Constructs a Rhino_DotNet OnSurface that is a copy of a given curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_ToOnXform">ToOnXform</a></td><td>
Constructs a Rhino_DotNet OnXform from a given RhinoCommon Transform.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_TryCopyFromOnArc">TryCopyFromOnArc</a></td><td>
Attempts to copy the contents of a RMA.OpenNURBS.OnArc to a Rhino.Geometry.Arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_Interop_TryCopyToOnArc">TryCopyToOnArc</a></td><td>
Attempts to copy the contents of a Rhino.Geometry.Arc to a RMA.OpenNURBS.OnArc.</td></tr></table>&nbsp;
<a href="#interop-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
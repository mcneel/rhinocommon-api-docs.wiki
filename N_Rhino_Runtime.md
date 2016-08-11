# Rhino.Runtime Namespace
 

\[Missing <summary> documentation for "N:Rhino.Runtime"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_AssemblyResolver">AssemblyResolver</a></td><td>
Assembly Resolver for the Rhino App Domain.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_CommonObject">CommonObject</a></td><td>
Base class for .NET classes that wrap C++ unmanaged Rhino classes.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_DocumentCollectedException">DocumentCollectedException</a></td><td>
Represents the error that happen when a class user attempts to execute a modifying operation on an object that has been added to a document.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_HostUtils">HostUtils</a></td><td>
Contains static methods to deal with teh runtime environment.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_Interop">Interop</a></td><td>
Contains static methods to marshal objects between RhinoCommon and legacy Rhino_DotNet or C++.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_PythonCompiledCode">PythonCompiledCode</a></td><td>
Represents scripting compiled code.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_PythonScript">PythonScript</a></td><td>
Represents a Python script.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_RdkNotLoadedException">RdkNotLoadedException</a></td><td>
Is thrown when the RDK is not loaded.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Runtime_Skin">Skin</a></td><td>
Represents a customized environment that changes the appearance of Rhino. 
Skin DLLs must contain a single class that derives from the Skin class.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Rhino_Runtime_IPlatformServiceLocator">IPlatformServiceLocator</a></td><td>
Get platform specific services that are used internally for general cross platform funtions in RhinoCommon. This includes services like localization and GUI components that have concrete implementations in the RhinoWindows or RhinoMac assemblies</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_Rhino_Runtime_HostUtils_ExceptionReportDelegate">HostUtils.ExceptionReportDelegate</a></td><td>
Represents a reference to a method that will be called when an exception occurs.</td></tr></table>&nbsp;

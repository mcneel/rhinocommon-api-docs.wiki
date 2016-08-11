# HostUtils Class
 

Contains static methods to deal with teh runtime environment.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Runtime.HostUtils<br />
**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class HostUtils
```

**VB**<br />
``` VB
Public NotInheritable Class HostUtils
```

The HostUtils type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Runtime_HostUtils_RunningInMono">RunningInMono</a></td><td>
Tests if this process is currently executing under the Mono runtime.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Runtime_HostUtils_RunningInRhino">RunningInRhino</a></td><td>
Tests if RhinoCommon is currently executing inside of the Rhino.exe process. There are other cases where RhinoCommon could be running; specifically inside of Visual Studio when something like a windows form is being worked on in the resource editor or running stand-alone when compiled to be used as a version of OpenNURBS.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Runtime_HostUtils_RunningOnOSX">RunningOnOSX</a></td><td>
Tests if this process is currently executing on the Mac OSX platform.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Runtime_HostUtils_RunningOnWindows">RunningOnWindows</a></td><td>
Tests if this process is currently executing on the Windows platform.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Runtime_HostUtils_SendDebugToCommandLine">SendDebugToCommandLine</a></td><td>
Gets or sets whether debug messages are printed to the command line.</td></tr></table>&nbsp;
<a href="#hostutils-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_CheckForRdk">CheckForRdk</a></td><td>
Determines if the RDK is loaded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_CreateCommands">CreateCommands(PlugIn)</a></td><td>
Parses a plugin and create all the commands defined therein.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_CreateCommands_1">CreateCommands(IntPtr, Assembly)</a></td><td>
Parses a plugin and create all the commands defined therein.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_CreatePlugIn">CreatePlugIn</a></td><td>
Instantiates a plug-in type and registers the associated commands and classes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_DebugDumpToString">DebugDumpToString(BezierCurve)</a></td><td>
Gets the debug dumps. This is a text description of the geometric contents. DebugDump() is intended for debugging and is not suitable for creating high quality text descriptions of an object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_DebugDumpToString_1">DebugDumpToString(GeometryBase)</a></td><td>
Gets the debug dumps. This is a text description of the geometric contents. DebugDump() is intended for debugging and is not suitable for creating high quality text descriptions of an object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_DebugString">DebugString(String)</a></td><td>
Prints a debug message to the Rhino Command Line. The message will only appear if the SendDebugToCommandLine property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_DebugString_1">DebugString(String, Object[])</a></td><td>
Prints a debug message to the Rhino Command Line. The message will only appear if the SendDebugToCommandLine property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_DisplayOleAlerts">DisplayOleAlerts</a></td><td>
Defines if Ole alerts ("Server busy") alerts should be visualized. 
This function makes no sense on Mono.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_ExceptionReport">ExceptionReport(Exception)</a></td><td>
Informs RhinoCommon of an exception that has been handled but that the developer wants to screen.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_ExceptionReport_1">ExceptionReport(String, Exception)</a></td><td>
Informs RhinoCommon of an exception that has been handled but that the developer wants to screen.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_GetAssemblySearchPaths">GetAssemblySearchPaths</a></td><td>
Returns list of directory names where additional assemblies (plug-ins, DLLs, Grasshopper components) may be located</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_GetPlatformService__1">GetPlatformService(T)</a></td><td>
For internal use only</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_GetRhinoDotNetAssembly">GetRhinoDotNetAssembly</a></td><td>
Only works on Windows. Returns null on Mac.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_InitializeRhinoCommon">InitializeRhinoCommon</a></td><td>
Makes sure all static RhinoCommon components is set up correctly. This happens automatically when a plug-in is loaded, so you probably won't have to call this method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_InitializeZooClient">InitializeZooClient</a></td><td>
Initializes the ZooClient and Rhino license manager, this should get called automatically when RhinoCommon is loaded so you probably won't have to call this method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_InPlaceConstCast">InPlaceConstCast</a></td><td>
DO NOT USE UNLESS YOU ARE CERTAIN ABOUT THE IMPLICATIONS. 
This is an expert user function which should not be needed in most cases. This function is similar to a const_cast in C++ to allow an object to be made temporarily modifiable without causing RhinoCommon to convert the class from const to non-const by creating a duplicate.

You must call this function with a true parameter, make your modifications, and then restore the const flag by calling this function again with a false parameter. If you have any questions, please contact McNeel developer support before using!</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_RegisterDynamicCommand">RegisterDynamicCommand</a></td><td>
Adds a new dynamic command to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_SetInShutDown">SetInShutDown</a></td><td>
Informs the runtime that the application is shutting down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_HostUtils_UnhandledThreadException">UnhandledThreadException</a></td><td>
Exception handler for exceptions occuring on the UI thread</td></tr></table>&nbsp;
<a href="#hostutils-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Runtime_HostUtils_OnExceptionReport">OnExceptionReport</a></td><td>
Is raised when an exception is reported with one of the <a href="M_Rhino_Runtime_HostUtils_ExceptionReport">ExceptionReport(Exception)</a> method.</td></tr></table>&nbsp;
<a href="#hostutils-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
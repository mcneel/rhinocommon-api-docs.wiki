# HostUtils Methods
 

The <a href="T_Rhino_Runtime_HostUtils">HostUtils</a> type exposes the following members.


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
<a href="#hostutils-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Runtime_HostUtils">HostUtils Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
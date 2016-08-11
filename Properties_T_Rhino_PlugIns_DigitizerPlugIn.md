# DigitizerPlugIn Properties
 

The <a href="T_Rhino_PlugIns_DigitizerPlugIn">DigitizerPlugIn</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_Assembly">Assembly</a></td><td>
Source assembly for this plug-in.
 (Inherited from <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Rhino_PlugIns_DigitizerPlugIn_DigitizerUnitSystem">DigitizerUnitSystem</a></td><td>
Unit system of the points the digitizer passes to SendPoint(). Rhino uses this value when it calibrates a digitizer. This unit system must be not change.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_Id">Id</a></td><td> (Inherited from <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_LoadAtStartup">LoadAtStartup</a></td><td> **Obsolete. ** (Inherited from <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_LoadTime">LoadTime</a></td><td>
Plug-ins are typically loaded on demand when they are first needed. You can change this behavior to load the plug-in at during different stages in time by overriding this property.
 (Inherited from <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_Name">Name</a></td><td> (Inherited from <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Rhino_PlugIns_DigitizerPlugIn_PointTolerance">PointTolerance</a></td><td>
The point tolerance is the distance the digitizer must move (in digitizer coordinates) for a new point to be considered real rather than noise. Small desktop digitizer arms have values like 0.001 inches and 0.01 millimeters. This value should never be smaller than the accuracy of the digitizing device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_Settings">Settings</a></td><td>
Persistent plug-in settings.
 (Inherited from <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_SettingsDirectory">SettingsDirectory</a></td><td> (Inherited from <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_SettingsDirectoryAllUsers">SettingsDirectoryAllUsers</a></td><td> (Inherited from <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_Version">Version</a></td><td> (Inherited from <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a>.)</td></tr></table>&nbsp;
<a href="#digitizerplugin-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_DigitizerPlugIn">DigitizerPlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />
# Skin Class
 

Represents a customized environment that changes the appearance of Rhino. 
Skin DLLs must contain a single class that derives from the Skin class.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Runtime.Skin<br />
**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract class Skin
```

**VB**<br />
``` VB
Public MustInherit Class Skin
```

The Skin type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin__ctor">Skin</a></td><td>
Initializes a new instance of the Skin class.</td></tr></table>&nbsp;
<a href="#skin-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Runtime_Skin_ActiveSkin">ActiveSkin</a></td><td>
Any time Rhino is running there is at most one skin being used (and possibly no skin). If a RhinoCommon based Skin class is being used, use ActiveSkin to get at the instance of this Skin class. May return null if no Skin is being used or if the skin is not a RhinoCommon based skin.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Rhino_Runtime_Skin_ApplicationName">ApplicationName</a></td><td>
If you want to provide a custom name for your skin.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Rhino_Runtime_Skin_MainRhinoIcon">MainRhinoIcon</a></td><td>
If you want to provide a custom icon for your skin.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_Skin_Settings">Settings</a></td><td>
Gets access to the skin persistent settings.</td></tr></table>&nbsp;
<a href="#skin-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin_HideSplash">HideSplash</a></td><td>
Is called when the splash screen should be hidden.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin_OnBeginLoadAtStartPlugIns">OnBeginLoadAtStartPlugIns</a></td><td>
Is called when the first plug-in that loads at start-up is going to be loaded.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin_OnBeginLoadPlugIn">OnBeginLoadPlugIn</a></td><td>
Is called when a specific plug-in is going to be loaded.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin_OnBuiltInCommandsRegistered">OnBuiltInCommandsRegistered</a></td><td>
Is called when built-in commands are registered.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin_OnEndLoadAtStartPlugIns">OnEndLoadAtStartPlugIns</a></td><td>
Is called after all of the load at start plug-ins have been loaded.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin_OnEndLoadPlugIn">OnEndLoadPlugIn</a></td><td>
Is called after each plug-in has been loaded.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin_OnLicenseCheckCompleted">OnLicenseCheckCompleted</a></td><td>
Is called when the license check is completed.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin_OnMainFrameWindowCreated">OnMainFrameWindowCreated</a></td><td>
Is called when the main frame window is created.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin_ShowHelp">ShowHelp</a></td><td>
Called when the "help" splash screen should be shown. Default implementation just calls ShowSplash()</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_Skin_ShowSplash">ShowSplash</a></td><td>
Is called when the splash screen should be shown.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#skin-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />
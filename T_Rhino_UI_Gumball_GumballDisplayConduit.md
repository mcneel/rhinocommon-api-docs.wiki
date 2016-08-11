# GumballDisplayConduit Class
 

\[Missing <summary> documentation for "T:Rhino.UI.Gumball.GumballDisplayConduit"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.UI.Gumball.GumballDisplayConduit<br />
**Namespace:**&nbsp;<a href="N_Rhino_UI_Gumball">Rhino.UI.Gumball</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class GumballDisplayConduit : IDisposable
```

**VB**<br />
``` VB
Public Class GumballDisplayConduit
	Implements IDisposable
```

The GumballDisplayConduit type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_Gumball_GumballDisplayConduit__ctor">GumballDisplayConduit</a></td><td>
Initializes a new instance of the GumballDisplayConduit class</td></tr></table>&nbsp;
<a href="#gumballdisplayconduit-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_Gumball_GumballDisplayConduit_BaseGumball">BaseGumball</a></td><td>
Starting location.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_Gumball_GumballDisplayConduit_Enabled">Enabled</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_Gumball_GumballDisplayConduit_Gumball">Gumball</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_Gumball_GumballDisplayConduit_GumballTransform">GumballTransform</a></td><td>
The gumball transformation is the transformation calculated by comparing the current gumball to the starting BaseGumball.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_Gumball_GumballDisplayConduit_InRelocate">InRelocate</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_Gumball_GumballDisplayConduit_PickResult">PickResult</a></td><td>
The inital mouse down event sets PickResult.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_Gumball_GumballDisplayConduit_PreTransform">PreTransform</a></td><td>
The pre-transform is a transformation that needs to be applied before the gumball transformation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_Gumball_GumballDisplayConduit_TotalTransform">TotalTransform</a></td><td>
The total transformation is GumballTransform * PreTransform.</td></tr></table>&nbsp;
<a href="#gumballdisplayconduit-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_Gumball_GumballDisplayConduit_CheckShiftAndControlKeys">CheckShiftAndControlKeys</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_Gumball_GumballDisplayConduit_Dispose">Dispose()</a></td><td>
Releases all resources used by the GumballDisplayConduit</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_Gumball_GumballDisplayConduit_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the GumballDisplayConduit and optionally releases the managed resources</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_Gumball_GumballDisplayConduit_Finalize">Finalize</a></td><td> (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_Gumball_GumballDisplayConduit_PickGumball">PickGumball</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_Gumball_GumballDisplayConduit_SetBaseGumball">SetBaseGumball(GumballObject)</a></td><td>
Contents of the gumball are copied to the base gumball of this class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_Gumball_GumballDisplayConduit_SetBaseGumball_1">SetBaseGumball(GumballObject, GumballAppearanceSettings)</a></td><td>
Contents of the gumball are copied to the base gumball of this class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_Gumball_GumballDisplayConduit_UpdateGumball">UpdateGumball</a></td><td /></tr></table>&nbsp;
<a href="#gumballdisplayconduit-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_UI_Gumball">Rhino.UI.Gumball Namespace</a><br />
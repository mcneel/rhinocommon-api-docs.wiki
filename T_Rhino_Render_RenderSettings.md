# RenderSettings Class
 

Contains settings used in rendering.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Render.RenderSettings<br />
**Namespace:**&nbsp;<a href="N_Rhino_Render">Rhino.Render</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class RenderSettings : IDisposable
```

**VB**<br />
``` VB
Public Class RenderSettings
	Implements IDisposable
```

The RenderSettings type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Render_RenderSettings__ctor">RenderSettings</a></td><td>
Initializes a new instance of the RenderSettings class.</td></tr></table>&nbsp;
<a href="#rendersettings-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_AmbientLight">AmbientLight</a></td><td>
Gets or sets the ambient light color used in rendering.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_AntialiasLevel">AntialiasLevel</a></td><td>
Gets or sets antialias level, used for render quality</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_BackgroundColorBottom">BackgroundColorBottom</a></td><td>
Gets or sets the background bottom color used in rendering.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_BackgroundColorTop">BackgroundColorTop</a></td><td>
Gets or sets the background top color used in rendering. 
Sets also the background color if a solid background color is set.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_BackgroundStyle">BackgroundStyle</a></td><td>
How the viewport's backgroun should be filled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_DepthCue">DepthCue</a></td><td>
Gets or sets a value indicating whether to render using depth cues. 
These are clues to help the perception of position and orientation of objects in the image.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_FlatShade">FlatShade</a></td><td>
Gets or sets a value indicating whether to render using flat shading.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_ImageSize">ImageSize</a></td><td>
Gets or sets a value indicating the size of the rendering result if UseViewportSize is set to false. If UseViewportSize is set to true, then this value is ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_RenderAnnotations">RenderAnnotations</a></td><td>
Gets or sets a value indicating whether to instruct the rendering engine to show annotations, such as linear dimensions or angular dimensions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_RenderBackfaces">RenderBackfaces</a></td><td>
Gets or sets a value indicating whether to render back faces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_RenderCurves">RenderCurves</a></td><td>
Gets or sets a value indicating whether to instruct the rendering engine to show curves.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_RenderIsoparams">RenderIsoparams</a></td><td>
Gets or sets a value indicating whether to instruct the rendering engine to show isocurves.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_RenderMeshEdges">RenderMeshEdges</a></td><td>
Gets or sets a value indicating whether to instruct the rendering engine to show mesh edges.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_RenderPoints">RenderPoints</a></td><td>
Gets or sets a value indicating whether to instruct the rendering engine to show points.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_ShadowmapLevel">ShadowmapLevel</a></td><td>
0=none, 1=normal, 2=best.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_UseHiddenLights">UseHiddenLights</a></td><td>
Gets or sets a value indicating whether to render using lights that are on layers that are off.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Render_RenderSettings_UseViewportSize">UseViewportSize</a></td><td>
Gets or sets a value indicating whether to use the resolution of the viewport being rendered or ImageSize when rendering</td></tr></table>&nbsp;
<a href="#rendersettings-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Render_RenderSettings_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Render_RenderSettings_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Render_RenderSettings_Finalize">Finalize</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#rendersettings-class">Back to Top</a>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Render">Rhino.Render Namespace</a><br />
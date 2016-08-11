# RhinoView Class
 

A RhinoView represents a single "window" display of a document. A view could contain one or many RhinoViewports (many in the case of Layout views with detail viewports). Standard Rhino modeling views have one viewport.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Display.RhinoView<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Display_RhinoPageView">Rhino.Display.RhinoPageView</a><br />
**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class RhinoView
```

**VB**<br />
``` VB
Public Class RhinoView
```

The RhinoView type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Display_RhinoView_ActiveViewport">ActiveViewport</a></td><td>
The ActiveViewport is the same as the MainViewport for standard RhinoViews. In a RhinoPageView, the active viewport may be the RhinoViewport of a child detail object. Most of the time, you will use ActiveViewport unless you explicitly need to work with the main viewport.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_ActiveViewportID">ActiveViewportID</a></td><td>
Returns viewport ID for the active viewport. Faster than ActiveViewport function when working with page views.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Bounds">Bounds</a></td><td>
Gets the size and location of the view including its nonclient elements, in pixels, relative to the parent control.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_ClientRectangle">ClientRectangle</a></td><td>
Gets the rectangle that represents the client area of the view.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Document">Document</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Display_RhinoView_EnableDrawing">EnableDrawing</a></td><td>
Gets or sets the 'drawing enabled' flag. By default, drawing is enabled. 
There are some rare situations where scipts want to disable drawing for a while.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Floating">Floating</a></td><td>
Floating state of RhinoView. if true, then the view will be in a floating frame window. Otherwise the view will be embeded in the main frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Handle">Handle</a></td><td>
Gets the window handle that this view is bound to.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_MainViewport">MainViewport</a></td><td>
A RhinoView contains a "main viewport" that fills the entire view client window. RhinoPageViews may also contain nested child RhinoViewports for implementing detail viewports. The MainViewport will always return this RhinoView's m_vp.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Maximized">Maximized</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_ScreenRectangle">ScreenRectangle</a></td><td>
Gets the rectangle that represents the client area of the view in screen coordinates.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_TitleVisible">TitleVisible</a></td><td>
Visibility of the viewport title window.</td></tr></table>&nbsp;
<a href="#rhinoview-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap">CaptureToBitmap()</a></td><td>
Capture View contents to a bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_4">CaptureToBitmap(Size)</a></td><td>
Capture View contents to a bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_1">CaptureToBitmap(DisplayModeDescription)</a></td><td>
Capture View contents to a bitmap using a display mode description to define how drawing is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_2">CaptureToBitmap(DisplayPipelineAttributes)</a></td><td>
Captures view contents to a bitmap using display attributes to define how drawing is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_5">CaptureToBitmap(Size, DisplayModeDescription)</a></td><td>
Capture View contents to a bitmap using a display mode description to define how drawing is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_6">CaptureToBitmap(Size, DisplayPipelineAttributes)</a></td><td>
Capture View contents to a bitmap using display attributes to define how drawing is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_3">CaptureToBitmap(Boolean, Boolean, Boolean)</a></td><td>
Captures the view contents to a bitmap allowing for visibility of grid and axes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_7">CaptureToBitmap(Size, Boolean, Boolean, Boolean)</a></td><td>
Captures a part of the view contents to a bitmap allowing for visibility of grid and axes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_ClientToScreen_1">ClientToScreen(Point)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_ClientToScreen">ClientToScreen(Point2d)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_Close">Close</a></td><td>
Remove this View from Rhino. DO NOT attempt to use this instance of this class after calling Close.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CreateShadedPreviewImage">CreateShadedPreviewImage</a></td><td>
Creates a bitmap preview image of model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CreateWireframePreviewImage">CreateWireframePreviewImage</a></td><td>
Creates a bitmap preview image of model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Display_RhinoView_Redraw">Redraw</a></td><td>
Redraws this view.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_ScreenToClient_1">ScreenToClient(Point)</a></td><td>
Converts a point in screen coordinates to client coordinates for this view.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_ScreenToClient">ScreenToClient(Point2d)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_SpeedTest">SpeedTest</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#rhinoview-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_RhinoView_Create">Create</a></td><td /></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_RhinoView_Destroy">Destroy</a></td><td /></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_RhinoView_Rename">Rename</a></td><td /></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_RhinoView_SetActive">SetActive</a></td><td /></tr></table>&nbsp;
<a href="#rhinoview-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Display">Rhino.Display Namespace</a><br />
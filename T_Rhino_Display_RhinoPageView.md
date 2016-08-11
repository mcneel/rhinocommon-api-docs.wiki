# RhinoPageView Class
 

A window that contains a single layout 'page'


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_Display_RhinoView">Rhino.Display.RhinoView</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Rhino.Display.RhinoPageView<br />
**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class RhinoPageView : RhinoView
```

**VB**<br />
``` VB
Public Class RhinoPageView
	Inherits RhinoView
```

The RhinoPageView type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoPageView_ActiveViewport">ActiveViewport</a></td><td>
The ActiveViewport is the same as the MainViewport for standard RhinoViews. In a RhinoPageView, the active viewport may be the RhinoViewport of a child detail object. Most of the time, you will use ActiveViewport unless you explicitly need to work with the main viewport.
 (Overrides <a href="P_Rhino_Display_RhinoView_ActiveViewport">RhinoView.ActiveViewport</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoPageView_ActiveViewportID">ActiveViewportID</a></td><td> (Overrides <a href="P_Rhino_Display_RhinoView_ActiveViewportID">RhinoView.ActiveViewportID</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Bounds">Bounds</a></td><td>
Gets the size and location of the view including its nonclient elements, in pixels, relative to the parent control.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_ClientRectangle">ClientRectangle</a></td><td>
Gets the rectangle that represents the client area of the view.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Document">Document</a></td><td> (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Floating">Floating</a></td><td>
Floating state of RhinoView. if true, then the view will be in a floating frame window. Otherwise the view will be embeded in the main frame.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Handle">Handle</a></td><td>
Gets the window handle that this view is bound to.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_MainViewport">MainViewport</a></td><td>
A RhinoView contains a "main viewport" that fills the entire view client window. RhinoPageViews may also contain nested child RhinoViewports for implementing detail viewports. The MainViewport will always return this RhinoView's m_vp.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Maximized">Maximized</a></td><td> (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Display_RhinoPageView_PageHeight">PageHeight</a></td><td>
Height of the page in the document's PageUnitSystem</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Display_RhinoPageView_PageIsActive">PageIsActive</a></td><td>
true if the page is active instead of any detail views. This occurs when the MainViewport.Id == ActiveViewportID.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Display_RhinoPageView_PageName">PageName</a></td><td>
Same as the MainViewport.Name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoPageView_PageNumber">PageNumber</a></td><td>
Gets or sets the runtime page number and updates the page number for all of the other pages. The first page has a value of 0</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Display_RhinoPageView_PageWidth">PageWidth</a></td><td>
Width of the page in the document's PageUnitSystem</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_ScreenRectangle">ScreenRectangle</a></td><td>
Gets the rectangle that represents the client area of the view in screen coordinates.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_TitleVisible">TitleVisible</a></td><td>
Visibility of the viewport title window.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr></table>&nbsp;
<a href="#rhinopageview-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Display_RhinoPageView_AddDetailView">AddDetailView</a></td><td>
Creates a detail view object that is displayed on this page and adds it to the doc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap">CaptureToBitmap()</a></td><td>
Capture View contents to a bitmap.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_4">CaptureToBitmap(Size)</a></td><td>
Capture View contents to a bitmap.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_1">CaptureToBitmap(DisplayModeDescription)</a></td><td>
Capture View contents to a bitmap using a display mode description to define how drawing is performed.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_2">CaptureToBitmap(DisplayPipelineAttributes)</a></td><td>
Captures view contents to a bitmap using display attributes to define how drawing is performed.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_5">CaptureToBitmap(Size, DisplayModeDescription)</a></td><td>
Capture View contents to a bitmap using a display mode description to define how drawing is performed.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_6">CaptureToBitmap(Size, DisplayPipelineAttributes)</a></td><td>
Capture View contents to a bitmap using display attributes to define how drawing is performed.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_3">CaptureToBitmap(Boolean, Boolean, Boolean)</a></td><td>
Captures the view contents to a bitmap allowing for visibility of grid and axes.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CaptureToBitmap_7">CaptureToBitmap(Size, Boolean, Boolean, Boolean)</a></td><td>
Captures a part of the view contents to a bitmap allowing for visibility of grid and axes.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_ClientToScreen_1">ClientToScreen(Point)</a></td><td> (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_ClientToScreen">ClientToScreen(Point2d)</a></td><td> (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_Close">Close</a></td><td>
Remove this View from Rhino. DO NOT attempt to use this instance of this class after calling Close.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CreateShadedPreviewImage">CreateShadedPreviewImage</a></td><td>
Creates a bitmap preview image of model.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_CreateWireframePreviewImage">CreateWireframePreviewImage</a></td><td>
Creates a bitmap preview image of model.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoPageView_GetDetailViews">GetDetailViews</a></td><td>
Gets a list of the detail view objects associated with this layout.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Display_RhinoView_Redraw">Redraw</a></td><td>
Redraws this view.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_ScreenToClient_1">ScreenToClient(Point)</a></td><td>
Converts a point in screen coordinates to client coordinates for this view.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_ScreenToClient">ScreenToClient(Point2d)</a></td><td> (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Display_RhinoPageView_SetActiveDetail">SetActiveDetail(Guid)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoPageView_SetActiveDetail_1">SetActiveDetail(String, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Display_RhinoPageView_SetPageAsActive">SetPageAsActive</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_RhinoView_SpeedTest">SpeedTest</a></td><td> (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#rhinopageview-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_RhinoPageView_PageViewSpaceChange">PageViewSpaceChange</a></td><td /></tr></table>&nbsp;
<a href="#rhinopageview-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Display">Rhino.Display Namespace</a><br />
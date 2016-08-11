# GripsDrawEventArgs Class
 

\[Missing <summary> documentation for "T:Rhino.DocObjects.Custom.GripsDrawEventArgs"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">System.EventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Display_DrawEventArgs">Rhino.Display.DrawEventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rhino.DocObjects.Custom.GripsDrawEventArgs<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class GripsDrawEventArgs : DrawEventArgs
```

**VB**<br />
``` VB
Public Class GripsDrawEventArgs
	Inherits DrawEventArgs
```

The GripsDrawEventArgs type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_GripsDrawEventArgs_ControlPolygonStyle">ControlPolygonStyle</a></td><td>
What kind of line is used to display things like control polygons. 0 = no control polygon, 1 = solid control polygon, 2 = dotted control polygon.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DrawEventArgs_Display">Display</a></td><td> (Inherited from <a href="T_Rhino_Display_DrawEventArgs">DrawEventArgs</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_GripsDrawEventArgs_DrawDynamicStuff">DrawDynamicStuff</a></td><td>
If true, then draw stuff that does not move when grips are dragged, like the control polygon of the "original" curve.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_GripsDrawEventArgs_DrawStaticStuff">DrawStaticStuff</a></td><td>
If true, then draw stuff that moves when grips are dragged, like the curve being bent by a dragged control point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_GripsDrawEventArgs_GripColor">GripColor</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_GripsDrawEventArgs_GripStatusCount">GripStatusCount</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_GripsDrawEventArgs_LockedGripColor">LockedGripColor</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DrawEventArgs_RhinoDoc">RhinoDoc</a></td><td> (Inherited from <a href="T_Rhino_Display_DrawEventArgs">DrawEventArgs</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_GripsDrawEventArgs_SelectedGripColor">SelectedGripColor</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DrawEventArgs_Viewport">Viewport</a></td><td> (Inherited from <a href="T_Rhino_Display_DrawEventArgs">DrawEventArgs</a>.)</td></tr></table>&nbsp;
<a href="#gripsdraweventargs-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_GripsDrawEventArgs_DrawControlPolygonLine">DrawControlPolygonLine(Line, GripStatus, GripStatus)</a></td><td>
Draws the lines in a control polygons. 
This is an helper function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_GripsDrawEventArgs_DrawControlPolygonLine_1">DrawControlPolygonLine(Line, Int32, Int32)</a></td><td>
Draws the lines in a control polygons. 
This is an helper function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_GripsDrawEventArgs_DrawControlPolygonLine_2">DrawControlPolygonLine(Point3d, Point3d, Int32, Int32)</a></td><td>
Draws the lines in a control polygons. 
This is an helper function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_GripsDrawEventArgs_GripStatus">GripStatus</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_GripsDrawEventArgs_RestoreViewportSettings">RestoreViewportSettings</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#gripsdraweventargs-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />
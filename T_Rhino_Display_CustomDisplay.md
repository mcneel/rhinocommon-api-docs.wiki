# CustomDisplay Class
 

Provides some basic (indeed, very basic) mechanisms for drawing custom geometry in viewports.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Display.CustomDisplay<br />
**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class CustomDisplay : IDisposable
```

**VB**<br />
``` VB
Public Class CustomDisplay
	Implements IDisposable
```

The CustomDisplay type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay__ctor">CustomDisplay</a></td><td>
Constructs a new CustomDisplay instance. You <i>must</i> call Dispose() when you are done with this instance, otherwise the display methods will never be switched off.</td></tr></table>&nbsp;
<a href="#customdisplay-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_CustomDisplay_ClippingBox">ClippingBox</a></td><td>
Gets the clipping box of this CustomDisplay.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_CustomDisplay_Enabled">Enabled</a></td><td>
Gets or sets the Enabled state of this CustomDisplay instance. If you wish to terminate this CustomDisplay, place a call to Dispose() instead.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_CustomDisplay_IsDisposed">IsDisposed</a></td><td>
Gets a value indicating whether this CustomDisplay instance has been disposed. Once a CustomDisplay has been disposed, you can no longer use it.</td></tr></table>&nbsp;
<a href="#customdisplay-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddArc">AddArc(Arc)</a></td><td>
Adds a new, black arc to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddArc_1">AddArc(Arc, Color)</a></td><td>
Adds a new, colored arc to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddArc_2">AddArc(Arc, Color, Int32)</a></td><td>
Adds a new, colored arc to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddCircle">AddCircle(Circle)</a></td><td>
Adds a new, black circle to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddCircle_1">AddCircle(Circle, Color)</a></td><td>
Adds a new, colored arc to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddCircle_2">AddCircle(Circle, Color, Int32)</a></td><td>
Adds a new, colored circle to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddCurve">AddCurve(Curve)</a></td><td>
Adds a new, black curve to the display list. The curve will be duplicated so changes to the original will not affect the display.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddCurve_1">AddCurve(Curve, Color)</a></td><td>
Adds a new, colored curve to the display list. The curve will be duplicated so changes to the original will not affect the display.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddCurve_2">AddCurve(Curve, Color, Int32)</a></td><td>
Adds a new, colored curve to the display list. The curve will be duplicated so changes to the original will not affect the display.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddLine">AddLine(Line)</a></td><td>
Adds a new, black line to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddLine_1">AddLine(Line, Color)</a></td><td>
Adds a new, colored line to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddLine_2">AddLine(Line, Color, Int32)</a></td><td>
Adds a new, colored line to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddPoint">AddPoint(Point3d)</a></td><td>
Adds a new, black point to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddPoint_1">AddPoint(Point3d, Color)</a></td><td>
Adds a new colored point to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddPoint_2">AddPoint(Point3d, Color, PointStyle, Int32)</a></td><td>
Adds a new stylized point to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddPoints">AddPoints(IEnumerable(Point3d))</a></td><td>
Adds a collection of black points to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddPoints_1">AddPoints(IEnumerable(Point3d), Color)</a></td><td>
Adds a collection of colored points to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddPoints_2">AddPoints(IEnumerable(Point3d), Color, PointStyle, Int32)</a></td><td>
Adds a collection of stylized points to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddPolygon">AddPolygon</a></td><td>
Adds a polygon to the drawing list. Polygons are not like Hatches, when you supply a concave polygon, the shading probably won't work.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddText">AddText(Text3d, Color)</a></td><td>
Adds a new 3D text object to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddText_1">AddText(String, Plane, Double)</a></td><td>
Adds a new, black 3D text object to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddText_2">AddText(String, Plane, Double, Color)</a></td><td>
Adds a new, colored 3D text object to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddVector">AddVector(Point3d, Vector3d)</a></td><td>
Adds a new, black vector to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddVector_1">AddVector(Point3d, Vector3d, Color)</a></td><td>
Adds a new, colored vector to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_AddVector_2">AddVector(Point3d, Vector3d, Color, Boolean)</a></td><td>
Adds a new, colored vector to the display list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_Clear">Clear</a></td><td>
Clear the drawing lists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_CustomDisplay_Dispose">Dispose</a></td><td>
Dispose this CustomDisplay instance. You must call this function in order to properly shut down the CustomDisplay.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#customdisplay-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Display">Rhino.Display Namespace</a><br />
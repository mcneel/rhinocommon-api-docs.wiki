# ConstructionPlane Class
 

Represents a contruction plane inside the document. 
Use Rhino.DocObjects.Tables.NamedConstructionPlaneTable methods and indexers to add and access a ConstructionPlane.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.DocObjects.ConstructionPlane<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class ConstructionPlane
```

**VB**<br />
``` VB
Public Class ConstructionPlane
```

The ConstructionPlane type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ConstructionPlane__ctor">ConstructionPlane</a></td><td>
Initializes a new instance of ConstructionPlane.</td></tr></table>&nbsp;
<a href="#constructionplane-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_DepthBuffered">DepthBuffered</a></td><td>
Gets or sets whether the grid is drawn on top of geometry. 
false=grid is always drawn behind 3d geometry

true=grid is drawn at its depth as a 3d plane and grid lines obscure things behind the grid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_GridLineCount">GridLineCount</a></td><td>
Gets or sets the total amount of grid lines in each direction.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_GridSpacing">GridSpacing</a></td><td>
Gets or sets the distance between grid lines.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_GridXColor">GridXColor</a></td><td>
Gets or sets the color of the grid X-axis mark.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_GridYColor">GridYColor</a></td><td>
Gets or sets the color of the grid Y-axis mark.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_GridZColor">GridZColor</a></td><td>
Gets or sets the color of the grid Z-axis mark.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_Name">Name</a></td><td>
Gets or sets the name of the grid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_Plane">Plane</a></td><td>
Gets or sets the geometric plane to use for construction.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_ShowAxes">ShowAxes</a></td><td>
Gets or sets whether the axes of the grid shuld be visible.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_ShowGrid">ShowGrid</a></td><td>
Gets or sets whether the grid itself should be visible.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_SnapSpacing">SnapSpacing</a></td><td>
when "grid snap" is enabled, the distance between snap points. Typically this is the same distance as grid spacing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_ThickLineColor">ThickLineColor</a></td><td>
Gets or sets the color of the thicker, wider line.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_ThickLineFrequency">ThickLineFrequency</a></td><td>
Gets or sets the recurrence of a wider line on the grid. 
0: No lines are thick, all are drawn thin.

1: All lines are thick.

2: Every other line is thick.

3: One line in three lines is thick (and two are thin).

4: ...</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ConstructionPlane_ThinLineColor">ThinLineColor</a></td><td>
Gets or sets the color of the thinner, less prominent line.</td></tr></table>&nbsp;
<a href="#constructionplane-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
<a href="#constructionplane-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
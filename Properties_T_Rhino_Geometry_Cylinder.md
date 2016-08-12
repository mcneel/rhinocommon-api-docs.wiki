# Cylinder Properties
 

The <a href="T_Rhino_Geometry_Cylinder">Cylinder</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cylinder_Axis">Axis</a></td><td>
Gets the axis direction of the cylinder.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cylinder_Center">Center</a></td><td>
Gets the center point of the defining circle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cylinder_Height1">Height1</a></td><td>
Gets or sets the start height of the cylinder.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cylinder_Height2">Height2</a></td><td>
Gets or sets the end height of the cylinder. If the end height equals the start height, the cylinder is presumed to be infinite.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cylinder_IsFinite">IsFinite</a></td><td>
true if the cylinder is finite (Height0 != Height1) false if the cylinder is infinite.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cylinder_IsValid">IsValid</a></td><td>
Gets a boolean value indicating whether this cylinder is valid. 
A valid cylinder is represented by a valid circle and two valid heights.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cylinder_Radius">Radius</a></td><td>
Gets or sets the radius of the cylinder.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cylinder_TotalHeight">TotalHeight</a></td><td>
Gets the height of the cylinder. Infinite cylinders have a height of zero, not Double.PositiveInfinity.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Cylinder_Unset">Unset</a></td><td>
Gets an invalid Cylinder.</td></tr></table>&nbsp;
<a href="#cylinder-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Cylinder">Cylinder Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
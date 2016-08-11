# TextEntity Properties
 

The <a href="T_Rhino_Geometry_TextEntity">TextEntity</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_TextEntity_AnnotativeScalingEnabled">AnnotativeScalingEnabled</a></td><td>
Scale annotation according to detail scale factor in paperspace or by 1.0 in paperspace and not in a detail Otherwise, dimscale or text scale is used</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_TextEntity_FontIndex">FontIndex</a></td><td>
Gets or sets the index of font in document font table used by the text.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_HasBrepForm">HasBrepForm</a></td><td>
Returns true if the Brep.TryConvertBrep function will be successful for this object
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_HasUserData">HasUserData</a></td><td>
Gets true if this class has any custom information attached to it through UserData.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AnnotationBase_Index">Index</a></td><td>
Index of DimensionStyleV5 in document DimStyle table used by the dimension.
 (Inherited from <a href="T_Rhino_Geometry_AnnotationBase">AnnotationBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDeformable">IsDeformable</a></td><td>
true if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDocumentControlled">IsDocumentControlled</a></td><td>
If true this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_IsValid">IsValid</a></td><td>
Tests an object to see if it is valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_TextEntity_Justification">Justification</a></td><td>
Gets or sets the justification of text in relation to its base point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_TextEntity_MaskColor">MaskColor</a></td><td>
Color to use for drawing a text mask when it is enabled. If the mask is enabled and MaskColor is System.Drawing.Color.Transparent, then the viewport's color will be used for the MaskColor</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_TextEntity_MaskEnabled">MaskEnabled</a></td><td>
Determines whether or not to draw a Text Mask</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_TextEntity_MaskOffset">MaskOffset</a></td><td>
Offset for the border around text of the rectangle used to draw the mask. This value multiplied by TextHeight is the offset on each side of the tight rectangle around the text characters to the mask rectangle. The default value is 0.1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_TextEntity_MaskUsesViewportColor">MaskUsesViewportColor</a></td><td>
If true, the viewport's color is used for the mask color. If false, the color defined by MaskColor is used</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AnnotationBase_NumericValue">NumericValue</a></td><td>
Gets the numeric value, depending on geometry type. 
LinearDimension: distance between arrow tips

RadialDimension: radius or diamater depending on type

AngularDimension: angle in degrees

Leader or Text: UnsetValue

 (Inherited from <a href="T_Rhino_Geometry_AnnotationBase">AnnotationBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_ObjectType">ObjectType</a></td><td>
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AnnotationBase_Plane">Plane</a></td><td>
Gets or sets the plane containing the annotation.
 (Inherited from <a href="T_Rhino_Geometry_AnnotationBase">AnnotationBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_AnnotationBase_Text">Text</a></td><td>
Gets or sets the text for this annotation.
 (Inherited from <a href="T_Rhino_Geometry_AnnotationBase">AnnotationBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AnnotationBase_TextFormula">TextFormula</a></td><td>
Gets or sets a formula for this annotation.
 (Inherited from <a href="T_Rhino_Geometry_AnnotationBase">AnnotationBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AnnotationBase_TextHeight">TextHeight</a></td><td>
Gets or sets the text height in model units.
 (Inherited from <a href="T_Rhino_Geometry_AnnotationBase">AnnotationBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserData">UserData</a></td><td>
List of custom information that is attached to this class.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserDictionary">UserDictionary</a></td><td>
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use sharable set of information.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_UserStringCount">UserStringCount</a></td><td>
Gets the amount of user strings.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr></table>&nbsp;
<a href="#textentity-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_TextEntity">TextEntity Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
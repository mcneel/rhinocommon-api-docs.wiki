# ArcCurve Properties
 

The <a href="T_Rhino_Geometry_ArcCurve">ArcCurve</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ArcCurve_AngleDegrees">AngleDegrees</a></td><td>
Gets the angles of this arc in degrees.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ArcCurve_AngleRadians">AngleRadians</a></td><td>
Gets the angles of this arc in radians.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ArcCurve_Arc">Arc</a></td><td>
Gets the arc that is contained within this ArcCurve.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_Degree">Degree</a></td><td>
Gets the maximum algebraic degree of any span or a good estimate if curve spans are not algebraic.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_Dimension">Dimension</a></td><td>
Gets the dimension of the object. 
The dimension is typically three. For parameter space trimming curves the dimension is two. In rare cases the dimension can be one or greater than three.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_Domain">Domain</a></td><td>
Gets or sets the domain of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_HasBrepForm">HasBrepForm</a></td><td>
Returns true if the Brep.TryConvertBrep function will be successful for this object
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_HasUserData">HasUserData</a></td><td>
Gets true if this class has any custom information attached to it through UserData.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_IsClosed">IsClosed</a></td><td>
Gets a value indicating whether or not this curve is a closed curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ArcCurve_IsCompleteCircle">IsCompleteCircle</a></td><td>
Gets a value indicating whether or not this curve can be represented by a complete circle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDeformable">IsDeformable</a></td><td>
true if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDocumentControlled">IsDocumentControlled</a></td><td>
If true this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_IsPeriodic">IsPeriodic</a></td><td>
Gets a value indicating whether or not this curve is considered to be Periodic.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_IsValid">IsValid</a></td><td>
Tests an object to see if it is valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_ObjectType">ObjectType</a></td><td>
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_PointAtEnd">PointAtEnd</a></td><td>
Evaluates point at the end of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_PointAtStart">PointAtStart</a></td><td>
Evaluates point at the start of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ArcCurve_Radius">Radius</a></td><td>
Gets the radius of this ArcCurve.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_SpanCount">SpanCount</a></td><td>
Gets the number of non-empty smooth (c-infinity) spans in the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_TangentAtEnd">TangentAtEnd</a></td><td>
Evaluate unit tangent vector at the end of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_TangentAtStart">TangentAtStart</a></td><td>
Evaluates the unit tangent vector at the start of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserData">UserData</a></td><td>
List of custom information that is attached to this class.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserDictionary">UserDictionary</a></td><td>
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use sharable set of information.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_UserStringCount">UserStringCount</a></td><td>
Gets the amount of user strings.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr></table>&nbsp;
<a href="#arccurve-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_ArcCurve">ArcCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
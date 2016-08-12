# BrepTrim Properties
 

The <a href="T_Rhino_Geometry_BrepTrim">BrepTrim</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_Brep">Brep</a></td><td>
Gets the Brep that owns this trim.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_Degree">Degree</a></td><td>
Gets the maximum algebraic degree of any span or a good estimate if curve spans are not algebraic.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_Dimension">Dimension</a></td><td>
Gets the dimension of the object. 
The dimension is typically three. For parameter space trimming curves the dimension is two. In rare cases the dimension can be one or greater than three.

 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_Domain">Domain</a></td><td>
Gets or sets the domain of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_Edge">Edge</a></td><td>
Brep edge this trim belongs to. This will be null for singular trims</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_EndVertex">EndVertex</a></td><td>
BrepVertex at end of trim</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_Face">Face</a></td><td>
Brep face this trim belongs to</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_HasBrepForm">HasBrepForm</a></td><td>
Returns true if the Brep.TryConvertBrep function will be successful for this object
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_HasUserData">HasUserData</a></td><td>
Gets true if this class has any custom information attached to it through UserData.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_IsClosed">IsClosed</a></td><td>
Gets a value indicating whether or not this curve is a closed curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDeformable">IsDeformable</a></td><td>
true if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDocumentControlled">IsDocumentControlled</a></td><td>
If true this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_IsoStatus">IsoStatus</a></td><td></td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_IsPeriodic">IsPeriodic</a></td><td>
Gets a value indicating whether or not this curve is considered to be Periodic.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_IsValid">IsValid</a></td><td>
Tests an object to see if it is valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_Loop">Loop</a></td><td>
Loop that this trim belongs to</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_ObjectType">ObjectType</a></td><td>
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_PointAtEnd">PointAtEnd</a></td><td>
Evaluates point at the end of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_PointAtStart">PointAtStart</a></td><td>
Evaluates point at the start of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_CurveProxy_ProxyCurveIsReversed">ProxyCurveIsReversed</a></td><td>
True if "this" is a curve is reversed from the "real" curve geometry
 (Inherited from <a href="T_Rhino_Geometry_CurveProxy">CurveProxy</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_SpanCount">SpanCount</a></td><td>
Gets the number of non-empty smooth (c-infinity) spans in the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_StartVertex">StartVertex</a></td><td>
BrepVertex at start of trim</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_TangentAtEnd">TangentAtEnd</a></td><td>
Evaluate unit tangent vector at the end of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Curve_TangentAtStart">TangentAtStart</a></td><td>
Evaluates the unit tangent vector at the start of the curve.
 (Inherited from <a href="T_Rhino_Geometry_Curve">Curve</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_TrimCurve">TrimCurve</a></td><td>
Gets the Brep.Curves2D 2d curve geometry used by this trim, or null.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_TrimCurveIndex">TrimCurveIndex</a></td><td>
Gets the Brep.Curves2D 2d curve index of the 2d curve geometry used by this trim, or -1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_TrimIndex">TrimIndex</a></td><td>
Gets the index of this trim in the Brep.Trims collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_BrepTrim_TrimType">TrimType</a></td><td>
Type of trim</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserData">UserData</a></td><td>
List of custom information that is attached to this class.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserDictionary">UserDictionary</a></td><td>
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use sharable set of information.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_UserStringCount">UserStringCount</a></td><td>
Gets the amount of user strings.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr></table>&nbsp;
<a href="#breptrim-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepTrim">BrepTrim Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
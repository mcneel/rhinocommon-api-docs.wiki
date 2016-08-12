# Transform Properties
 

The <a href="T_Rhino_Geometry_Transform">Transform</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_Determinant">Determinant</a></td><td>
The determinant of this 4x4 matrix.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Transform_Identity">Identity</a></td><td>
Gets a new identity transform matrix. An identity matrix defines no transformation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_IsIdentity">IsIdentity</a></td><td>
Return true if this Transform is the identity transform</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_IsValid">IsValid</a></td><td>
Gets a value indicating whether or not this Transform is a valid matrix. A valid transform matrix is not allowed to have any invalid numbers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_Item">Item</a></td><td>
Gets or sets the matrix value at the given row and column indixes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M00">M00</a></td><td>
Gets or sets this[0,0].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M01">M01</a></td><td>
Gets or sets this[0,1].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M02">M02</a></td><td>
Gets or sets this[0,2].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M03">M03</a></td><td>
Gets or sets this[0,3].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M10">M10</a></td><td>
Gets or sets this[1,0].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M11">M11</a></td><td>
Gets or sets this[1,1].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M12">M12</a></td><td>
Gets or sets this[1,2].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M13">M13</a></td><td>
Gets or sets this[1,3].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M20">M20</a></td><td>
Gets or sets this[2,0].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M21">M21</a></td><td>
Gets or sets this[2,1].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M22">M22</a></td><td>
Gets or sets this[2,2].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M23">M23</a></td><td>
Gets or sets this[2,3].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M30">M30</a></td><td>
Gets or sets this[3,0].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M31">M31</a></td><td>
Gets or sets this[3,1].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M32">M32</a></td><td>
Gets or sets this[3,2].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M33">M33</a></td><td>
Gets or sets this[3,3].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_SimilarityType">SimilarityType</a></td><td>
Gets a value indicating whether or not the Transform maintains similarity. The easiest way to think of Similarity is that any circle, when transformed, remains a circle. Whereas a non-similarity Transform deforms circles into ellipses.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Transform_Unset">Unset</a></td><td>
Gets an XForm filled with RhinoMath.UnsetValue.</td></tr></table>&nbsp;
<a href="#transform-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
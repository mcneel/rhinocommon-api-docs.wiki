# RTreeEventArgs Properties
 

The <a href="T_Rhino_Geometry_RTreeEventArgs">RTreeEventArgs</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_RTreeEventArgs_Cancel">Cancel</a></td><td>
Gets or sets a value that determines if the search should be conducted farther.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_RTreeEventArgs_Id">Id</a></td><td>
Gets the identifier of the found item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_RTreeEventArgs_IdB">IdB</a></td><td>
If search is using two r-trees, IdB is element b in the search.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_RTreeEventArgs_IdBPtr">IdBPtr</a></td><td>
If search is using two r-trees, IdB is the element b pointer in the search.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_RTreeEventArgs_IdPtr">IdPtr</a></td><td>
Gets the identifier pointer of the found item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_RTreeEventArgs_SearchBoundingBox">SearchBoundingBox</a></td><td>
Bounding box bounds used during a search. You may modify the box in a search callback to help reduce the bounds to search.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_RTreeEventArgs_SearchSphere">SearchSphere</a></td><td>
Sphere bounds used during a search. You can modify the sphere in a search callback to help reduce the bounds to search.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_RTreeEventArgs_Tag">Tag</a></td><td>
Gets or sets an arbitrary object that can be attached to this event args. This object will "stick" through a single search and can represent user-defined state.</td></tr></table>&nbsp;
<a href="#rtreeeventargs-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_RTreeEventArgs">RTreeEventArgs Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
# FileReadOptions Properties
 

The <a href="T_Rhino_FileIO_FileReadOptions">FileReadOptions</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_FileReadOptions_BatchMode">BatchMode</a></td><td>
true means you cannot ask questions during reading. (no dialogs, no "getters", etc.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_FileReadOptions_ImportMode">ImportMode</a></td><td>
true means we are merging whatever is being read into an existing document. This means you need to consider things like: 
If the information being read is in a different unit system, it should be scaled if UseScaleGeometry is true.

There can be existing layers, fonts, materials, dimension styles, hatch patterns, and so on with the same name as items being read from the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_FileReadOptions_ImportReferenceMode">ImportReferenceMode</a></td><td>
true means we are reading information for a work session reference model or a linked instance definition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_FileReadOptions_InsertMode">InsertMode</a></td><td>
true means we are reading information that will be used to create an instance definition or some other type of "inserting" that is supported by Rhino's "Insert" command.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_FileReadOptions_NewMode">NewMode</a></td><td>
true means we are reading template information in something like a OnFileNew event.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_FileReadOptions_OpenMode">OpenMode</a></td><td>
true means we are reading the information into an empty document. This means you need to consider things like:
&nbsp;<ul><li>Setting the unit system (if the file has a unit system)</li><li>Creating a default layer if one is not there.</li><li>Setting up appropriate views when you're finished reading.</li></ul></td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_FileReadOptions_ScaleGeometry">ScaleGeometry</a></td><td>

true: If ImportMode is true and the geometry in the file being read has a unit system different from the model's unit system, then apply the unit conversion scale to the file's geometry before adding it to the model.

false: Do not scale. Once case where this happens is when an instance definition is read from a file and the model space instance references have been scaled. In case the instance definition geometry cannot be scaled or the net result is that the size of the instance reference object is scaled by the square of the scale factor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_FileReadOptions_UseScaleGeometry">UseScaleGeometry</a></td><td>
If this parameter is true, then no questions are asked when unit conversion scaling is optional and the setting specified by ScaleGeometry is used.</td></tr></table>&nbsp;
<a href="#filereadoptions-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_FileIO_FileReadOptions">FileReadOptions Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />
# Light Properties
 

The <a href="T_Rhino_Geometry_Light">Light</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_Ambient">Ambient</a></td><td>
Gets or sets the ambient color.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_AttenuationVector">AttenuationVector</a></td><td>
Gets or Sets the attenuation vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_CoordinateSystem">CoordinateSystem</a></td><td>
Gets a value, determined by LightStyle, that explains whether the camera directions are relative to World or Camera spaces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_Light_Diffuse">Diffuse</a></td><td>
Gets or sets the diffuse color.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_Direction">Direction</a></td><td>
Gets or sets the vector direction of the camera.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_HasBrepForm">HasBrepForm</a></td><td>
Returns true if the Brep.TryConvertBrep function will be successful for this object
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_HasUserData">HasUserData</a></td><td>
Gets true if this class has any custom information attached to it through UserData.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_HotSpot">HotSpot</a></td><td>
The hot spot setting runs from 0.0 to 1.0 and is used to provides a linear interface for controling the focus or concentration of a spotlight. A hot spot setting of 0.0 corresponds to a spot exponent of 128. A hot spot setting of 1.0 corresponds to a spot exponent of 0.0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_Id">Id</a></td><td>
Gets the ID of this light.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_Intensity">Intensity</a></td><td>
Gets or sets the light intensity.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDeformable">IsDeformable</a></td><td>
true if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_IsDirectionalLight">IsDirectionalLight</a></td><td>
Gets a value indicating whether the light style is <a href="P_Rhino_Geometry_Light_LightStyle">LightStyle</a> CameraDirectional or WorldDirectional.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDocumentControlled">IsDocumentControlled</a></td><td>
If true this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_IsEnabled">IsEnabled</a></td><td>
Gets or sets a value that defines if the light is turned on (true) or off (false).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_IsLinearLight">IsLinearLight</a></td><td>
Gets a value indicating whether the light style is <a href="P_Rhino_Geometry_Light_LightStyle">LightStyle</a> WorldLinear.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_IsPointLight">IsPointLight</a></td><td>
Gets a value indicating whether the light style is <a href="P_Rhino_Geometry_Light_LightStyle">LightStyle</a> CameraPoint or WorldPoint.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_IsRectangularLight">IsRectangularLight</a></td><td>
Gets a value indicating whether the light style is <a href="P_Rhino_Geometry_Light_LightStyle">LightStyle</a> WorldRectangular.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_IsSpotLight">IsSpotLight</a></td><td>
Gets a value indicating whether the light style is <a href="P_Rhino_Geometry_Light_LightStyle">LightStyle</a> CameraSpot or WorldSpot.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_IsSunLight">IsSunLight</a></td><td>
Gets a value indicating whether this object is a Sun light.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_IsValid">IsValid</a></td><td>
Tests an object to see if it is valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_Length">Length</a></td><td>
Gets or sets the height in linear and rectangular lights. 
(ignored for non-linear/rectangular lights.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_LightStyle">LightStyle</a></td><td>
Gets or sets a light style on this camera.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_Location">Location</a></td><td>
Gets or sets the light or 3D position or location.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_Name">Name</a></td><td>
Gets or sets the spot light name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_ObjectType">ObjectType</a></td><td>
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_PerpendicularDirection">PerpendicularDirection</a></td><td>
Gets a perpendicular vector to the camera direction.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_PowerCandela">PowerCandela</a></td><td>
Gets or sets the light power in candelas (cd).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_PowerLumens">PowerLumens</a></td><td>
Gets or sets the light power in lumens (lm).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_PowerWatts">PowerWatts</a></td><td>
Gets or sets the light power in watts (W).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_Specular">Specular</a></td><td>
Gets or sets the specular color.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_SpotAngleRadians">SpotAngleRadians</a></td><td>
Gets or sets the spot angle in radians. 
Ignored for non-spot lights.

angle = 0 to pi/2 (0 to 90 degrees).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_SpotExponent">SpotExponent</a></td><td>
The spot exponent varies from 0.0 to 128.0 and provides an exponential interface for controling the focus or concentration of a spotlight (like the OpenGL GL_SPOT_EXPONENT parameter). The spot exponent and hot spot parameters are linked; changing one will change the other. A hot spot setting of 0.0 corresponds to a spot exponent of 128. A hot spot setting of 1.0 corresponds to a spot exponent of 0.0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_SpotLightShadowIntensity">SpotLightShadowIntensity</a></td><td>
Gets or sets the spot light shadow intensity. 
(ignored for non-spot lights.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserData">UserData</a></td><td>
List of custom information that is attached to this class.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserDictionary">UserDictionary</a></td><td>
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use sharable set of information.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_UserStringCount">UserStringCount</a></td><td>
Gets the amount of user strings.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Light_Width">Width</a></td><td>
Gets or sets the width in linear and rectangular lights. 
(ignored for non-linear/rectangular lights.)</td></tr></table>&nbsp;
<a href="#light-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Light">Light Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
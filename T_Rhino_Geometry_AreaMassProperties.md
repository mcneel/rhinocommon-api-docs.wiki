# AreaMassProperties Class
 

Contains static initialization methods and allows access to the computed metrics of area, area centroid and area moments in closed planar curves, in meshes, in surfaces, in hatches and in boundary representations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.AreaMassProperties<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class AreaMassProperties : IDisposable
```

**VB**<br />
``` VB
Public Class AreaMassProperties
	Implements IDisposable
```

The AreaMassProperties type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_Area">Area</a></td><td>
Gets the area solution.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_AreaError">AreaError</a></td><td>
Gets the uncertainty in the area calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_Centroid">Centroid</a></td><td>
Gets the area centroid in the world coordinate system.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidCoordinatesMomentsOfInertia">CentroidCoordinatesMomentsOfInertia</a></td><td>
Moments of inertia with respect to centroid coordinate system. X = integral of ((y-y0)^2 + (z-z0)^2) dm Y = integral of ((z-z0)^2 + (x-x0)^2) dm Z = integral of ((z-z0)^2 + (y-y0)^2) dm where (x0,y0,z0) = centroid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidCoordinatesMomentsOfInertiaError">CentroidCoordinatesMomentsOfInertiaError</a></td><td>
Uncertainty in centroid coordinates moments of inertia calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidCoordinatesRadiiOfGyration">CentroidCoordinatesRadiiOfGyration</a></td><td>
Radii of gyration with respect to centroid coordinate system. X = sqrt(integral of ((y-y0)^2 + (z-z0)^2) dm/M) Y = sqrt(integral of ((z-z0)^2 + (x-x0)^2) dm/M) Z = sqrt(integral of ((z-z0)^2 + (y-y0)^2) dm/M) where (x0,y0,z0) = centroid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidCoordinatesSecondMoments">CentroidCoordinatesSecondMoments</a></td><td>
Second moments with respect to centroid coordinate system. X = integral of (x-x0)^2 dm Y = integral of (y-y0)^2 dm Z = integral of (z-z0)^2 dm where (x0,y0,z0) = centroid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidCoordinatesSecondMomentsError">CentroidCoordinatesSecondMomentsError</a></td><td>
Uncertainty in centroid coordinates second moments calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidError">CentroidError</a></td><td>
Gets the uncertainty in the centroid calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesFirstMoments">WorldCoordinatesFirstMoments</a></td><td>
Returns the world coordinate first moments if they were able to be calculated. X is integral of "x dm" over the area Y is integral of "y dm" over the area Z is integral of "z dm" over the area.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesFirstMomentsError">WorldCoordinatesFirstMomentsError</a></td><td>
Uncertainty in world coordinates first moments calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesMomentsOfInertia">WorldCoordinatesMomentsOfInertia</a></td><td>
The moments of inertia about the world coordinate axes. X = integral of (y^2 + z^2) dm Y = integral of (z^2 + x^2) dm Z = integral of (z^2 + y^2) dm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesMomentsOfInertiaError">WorldCoordinatesMomentsOfInertiaError</a></td><td>
Uncertainty in world coordinates moments of inertia calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesProductMoments">WorldCoordinatesProductMoments</a></td><td>
Returns the world coordinate product moments if they were able to be calculated. X is integral of "xy dm" over the area Y is integral of "yz dm" over the area Z is integral of "zx dm" over the area.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesProductMomentsError">WorldCoordinatesProductMomentsError</a></td><td>
Uncertainty in world coordinates second moments calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesRadiiOfGyration">WorldCoordinatesRadiiOfGyration</a></td><td>
Radii of gyration with respect to world coordinate system. X = sqrt(integral of (y^2 + z^2) dm/M) Y = sqrt(integral of (z^2 + x^2) dm/M) Z = sqrt(integral of (z^2 + y^2) dm/M)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesSecondMoments">WorldCoordinatesSecondMoments</a></td><td>
Returns the world coordinate first moments if they were able to be calculated. X is integral of "xx dm" over the area Y is integral of "yy dm" over the area Z is integral of "zz dm" over the area.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesSecondMomentsError">WorldCoordinatesSecondMomentsError</a></td><td>
Uncertainty in world coordinates second moments calculation.</td></tr></table>&nbsp;
<a href="#areamassproperties-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_AreaMassProperties_Compute">Compute(Brep)</a></td><td>
Computes an AreaMassProperties for a brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_AreaMassProperties_Compute_1">Compute(Curve)</a></td><td>
Computes an AreaMassProperties for a closed planar curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_AreaMassProperties_Compute_6">Compute(IEnumerable(GeometryBase))</a></td><td>
Computes the Area properties for a collection of geometric objects. At present only Breps, Surfaces, Meshes and Planar Closed Curves are supported.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_AreaMassProperties_Compute_3">Compute(Hatch)</a></td><td>
Computes an AreaMassProperties for a hatch.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_AreaMassProperties_Compute_4">Compute(Mesh)</a></td><td>
Computes an AreaMassProperties for a mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_AreaMassProperties_Compute_5">Compute(Surface)</a></td><td>
Computes an AreaMassProperties for a surface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_AreaMassProperties_Compute_2">Compute(Curve, Double)</a></td><td>
Computes an AreaMassProperties for a closed planar curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_AreaMassProperties_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_AreaMassProperties_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_AreaMassProperties_Finalize">Finalize</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#areamassproperties-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
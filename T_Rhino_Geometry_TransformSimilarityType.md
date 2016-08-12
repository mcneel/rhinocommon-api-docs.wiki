# TransformSimilarityType Enumeration
 

Lists all possible outcomes for transform similarity.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum TransformSimilarityType
```

**VB**<br />
``` VB
Public Enumeration TransformSimilarityType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.TransformSimilarityType.OrientationReversing">**OrientationReversing**</td><td>-1</td><td>Similarity is preserved, but orientation is flipped.</td></tr><tr><td /><td target="F:Rhino.Geometry.TransformSimilarityType.NotSimilarity">**NotSimilarity**</td><td>0</td><td>Similarity is not preserved. Geometry needs to be deformable for this Transform to operate correctly.</td></tr><tr><td /><td target="F:Rhino.Geometry.TransformSimilarityType.OrientationPreserving">**OrientationPreserving**</td><td>1</td><td>Similarity and orientation are preserved.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
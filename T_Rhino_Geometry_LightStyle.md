# LightStyle Enumeration
 

Defines enumerated values to represent light styles or types, such as directional or spotlight.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum LightStyle
```

**VB**<br />
``` VB
Public Enumeration LightStyle
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.LightStyle.None">**None**</td><td>0</td><td>No light type. This is the default value of the enumeration type.</td></tr><tr><td /><td target="F:Rhino.Geometry.LightStyle.CameraDirectional">**CameraDirectional**</td><td>4</td><td>Light location and direction in camera coordinates. +x points to right, +y points up, +z points towards camera.</td></tr><tr><td /><td target="F:Rhino.Geometry.LightStyle.CameraPoint">**CameraPoint**</td><td>5</td><td>Light location and direction in camera coordinates. +x points to right, +y points up, +z points towards camera.</td></tr><tr><td /><td target="F:Rhino.Geometry.LightStyle.CameraSpot">**CameraSpot**</td><td>6</td><td>Light location and direction in camera coordinates. +x points to right, +y points up, +z points towards camera.</td></tr><tr><td /><td target="F:Rhino.Geometry.LightStyle.WorldDirectional">**WorldDirectional**</td><td>7</td><td>Light location and direction in world coordinates.</td></tr><tr><td /><td target="F:Rhino.Geometry.LightStyle.WorldPoint">**WorldPoint**</td><td>8</td><td>Light location and direction in world coordinates.</td></tr><tr><td /><td target="F:Rhino.Geometry.LightStyle.WorldSpot">**WorldSpot**</td><td>9</td><td>Light location and direction in world coordinates.</td></tr><tr><td /><td target="F:Rhino.Geometry.LightStyle.Ambient">**Ambient**</td><td>10</td><td>Ambient light.</td></tr><tr><td /><td target="F:Rhino.Geometry.LightStyle.WorldLinear">**WorldLinear**</td><td>11</td><td>Linear light in world coordinates.</td></tr><tr><td /><td target="F:Rhino.Geometry.LightStyle.WorldRectangular">**WorldRectangular**</td><td>12</td><td>Rectangular light in world coordinates.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
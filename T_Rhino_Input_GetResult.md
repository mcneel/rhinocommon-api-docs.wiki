# GetResult Enumeration
 

Possible results from GetObject.Get(), GetPoint.Get(), etc...

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum GetResult
```

**VB**<br />
``` VB
Public Enumeration GetResult
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Input.GetResult.NoResult">**NoResult**</td><td>0</td><td /></tr><tr><td /><td target="F:Rhino.Input.GetResult.Cancel">**Cancel**</td><td>1</td><td>User wants to cancel current command.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Nothing">**Nothing**</td><td>2</td><td>User pressed enter - typically used to accept defaults.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Option">**Option**</td><td>3</td><td>User specified an option - call Option() to get option index.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Number">**Number**</td><td>4</td><td>User entered a real number - call Number() to get value.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Color">**Color**</td><td>5</td><td>User entered a color - call Color() to get value.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Undo">**Undo**</td><td>6</td><td>User pressed undo.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Miss">**Miss**</td><td>7</td><td>User clicked and missed.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Point">**Point**</td><td>8</td><td>User picked 3d point - call Point() to get 3d point.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Point2d">**Point2d**</td><td>9</td><td>User picked 2d window point in CRhinoGetPoint::Get2dPoint() call ON_2dPoint() to get the point and View() to get the view.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Line2d">**Line2d**</td><td>10</td><td>User picked a 2d line in CRhinoGetPoint::Get2dLine() call Line2d() to get the line and View() to get the view.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Rectangle2d">**Rectangle2d**</td><td>11</td><td>User picked a 2d rectangle in CRhinoGetPoint::Get2dRectangle() call Rectangle2d() to get the rectangle and View() to get the view.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Object">**Object**</td><td>12</td><td>User selected an object - call Object() to get object.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.String">**String**</td><td>13</td><td>User typed a string - call String() to get the string.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.CustomMessage">**CustomMessage**</td><td>14</td><td>A custom message was posted to the RhinoGet</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Timeout">**Timeout**</td><td>15</td><td>The getter waited for the amount of time specifed in RhinoGet::SetWaitDuration() and then gave up.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Circle">**Circle**</td><td>16</td><td>call CRhinoGetCircle::GetCircle() to get the circle.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Plane">**Plane**</td><td>17</td><td>call CRhinoGetPlane::GetPlane() to get the plane.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Cylinder">**Cylinder**</td><td>18</td><td>call CRhinoGetCylinder::GetCylinder() to get the cylinder.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Sphere">**Sphere**</td><td>19</td><td>call CRhinoGetSphere::GetSphere() to get the sphere.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Angle">**Angle**</td><td>20</td><td>call CRhinoGetAngle::Angle() to get the angle in radians (CRhinoGetAngle() returns this for typed number, too).</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Distance">**Distance**</td><td>21</td><td>call CRhinoGetDistance::Distance() to get the distance value.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Direction">**Direction**</td><td>22</td><td>call CRhinoGetDirection::Direction() to get the direction vector.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.Frame">**Frame**</td><td>23</td><td>call CRhinoGetFrame::Frame() to get the frame that was picked.</td></tr><tr><td /><td target="F:Rhino.Input.GetResult.User1">**User1**</td><td>4294967295</td><td /></tr><tr><td /><td target="F:Rhino.Input.GetResult.User2">**User2**</td><td>4294967294</td><td /></tr><tr><td /><td target="F:Rhino.Input.GetResult.User3">**User3**</td><td>4294967293</td><td /></tr><tr><td /><td target="F:Rhino.Input.GetResult.User4">**User4**</td><td>4294967292</td><td /></tr><tr><td /><td target="F:Rhino.Input.GetResult.User5">**User5**</td><td>4294967291</td><td /></tr><tr><td /><td target="F:Rhino.Input.GetResult.ExitRhino">**ExitRhino**</td><td>268435455</td><td>Stop now, do not cleaup, just return ASAP.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_Input">Rhino.Input Namespace</a><br />
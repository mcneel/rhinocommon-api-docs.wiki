# ComponentStatus Structure
 

Provides information about selection, highlighting, visibility, editability and integrity states of a component. 
This structure is immutable.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public struct ComponentStatus : IEquatable<ComponentStatus>
```

**VB**<br />
``` VB
Public Structure ComponentStatus
	Implements IEquatable(Of ComponentStatus)
```

The ComponentStatus type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_ComponentStatus_AllSet">AllSet</a></td><td>
All flags are checked.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_ComponentStatus_Clear">Clear</a></td><td>
This is the default value and equal to undefined.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_ComponentStatus_Damaged">Damaged</a></td><td>
The damaged flag is checked.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_ComponentStatus_Hidden">Hidden</a></td><td>
The hidden flag is checked.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_ComponentStatus_Highlighted">Highlighted</a></td><td>
The highlight selection flag is checked.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ComponentStatus_IsClear">IsClear</a></td><td>
True if every setting is 0 or false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ComponentStatus_IsDamaged">IsDamaged</a></td><td>
Returns false if component is not damaged. True otherwise.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ComponentStatus_IsHidden">IsHidden</a></td><td>
Returns true if hidden. False otherwise.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ComponentStatus_IsHighlighted">IsHighlighted</a></td><td>
Returns true if highlighted. False otherwise.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ComponentStatus_IsLocked">IsLocked</a></td><td>
Returns true if locked. False otherwise.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ComponentStatus_IsSelected">IsSelected</a></td><td>
Returns true if selected or selected persistent. False otherwise.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ComponentStatus_IsSelectedPersistent">IsSelectedPersistent</a></td><td>
Returns true if selected persistent. False otherwise.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_ComponentStatus_Locked">Locked</a></td><td>
The locked flag is checked.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_ComponentStatus_Selected">Selected</a></td><td>
The selection flag is checked.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_ComponentStatus_SelectedPersistent">SelectedPersistent</a></td><td>
The persistent selection flag is checked.</td></tr></table>&nbsp;
<a href="#componentstatus-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ComponentStatus_Equals_1">Equals(Object)</a></td><td>
Determines if an object and this are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ComponentStatus_Equals">Equals(ComponentStatus)</a></td><td>
Determines if another ComponentStatus and this are equal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ComponentStatus_GetHashCode">GetHashCode</a></td><td>
Serves as a special hash function. The inner value is used for the purpose.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ComponentStatus_HasAllEqualStates">HasAllEqualStates</a></td><td>
For the purposes of this test, Selected and SelectedPersistent are considered equal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ComponentStatus_HasNoEqualStates">HasNoEqualStates</a></td><td>
For the purposes of this test, Selected and SelectedPersistent are considered equal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ComponentStatus_HasSomeEqualStates">HasSomeEqualStates</a></td><td>
For the purposes of this test, Selected and SelectedPersistent are considered equal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ComponentStatus_ToString">ToString</a></td><td>
Provides a string representation of this ComponentStatus.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ComponentStatus_WithStates">WithStates</a></td><td>
Activates any information flag described in any of the two input component statuses and returns a new ComponentStatus with those flags checked.</td></tr></table>&nbsp;
<a href="#componentstatus-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_ComponentStatus_op_Addition">Addition</a></td><td>
Sets flags from both component states and returns a new ComponentStatus.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_ComponentStatus_op_Equality">Equality</a></td><td>
Determines if two ComponentStatus objects are equal.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_ComponentStatus_op_Inequality">Inequality</a></td><td>
Determines if two ComponentStatus objects differ.</td></tr></table>&nbsp;
<a href="#componentstatus-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
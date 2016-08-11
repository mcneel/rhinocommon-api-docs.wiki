# ObjectMode Enumeration
 

Defines enumerated values for the display and behavior of single objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum ObjectMode
```

**VB**<br />
``` VB
Public Enumeration ObjectMode
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectMode.Normal">**Normal**</td><td>0</td><td>Object mode comes from layer.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectMode.Hidden">**Hidden**</td><td>1</td><td>Not visible, object cannot be selected or changed.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectMode.Locked">**Locked**</td><td>2</td><td>Visible, object cannot be selected or changed.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectMode.InstanceDefinitionObject">**InstanceDefinitionObject**</td><td>3</td><td>Object is part of an InstanceDefinition. The InstanceDefinition m_object_uuid[] array will contain this object attribute's uuid.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
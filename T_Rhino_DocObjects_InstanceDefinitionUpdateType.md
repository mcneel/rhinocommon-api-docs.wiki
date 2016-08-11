# InstanceDefinitionUpdateType Enumeration
 

The possible relationships between the instance definition geometry and the archive containing the original defition.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum InstanceDefinitionUpdateType
```

**VB**<br />
``` VB
Public Enumeration InstanceDefinitionUpdateType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionUpdateType.Static">**Static**</td><td>0</td><td>The Rhino user interface uses the term "Embedded" for Static update types. This instance definition is never updated. If m_source_archive is set, it records the origin of the instance definition geometry, but m_source_archive is never used to update the instance definition.</td></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionUpdateType.Embedded">**Embedded**</td><td>1</td><td> **Obsolete. **This instance definition geometry was imported from another archive (m_source_archive) and is embedded. If m_source_archive changes, the user is asked if they want to update the instance definition.</td></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionUpdateType.LinkedAndEmbedded">**LinkedAndEmbedded**</td><td>2</td><td>This instance definition geometry was imported from another archive (m_source_archive) and is embedded. If m_source_archive changes, the instance definition is automatically updated. If m_source_archive is not available, the instance definition is still valid.</td></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionUpdateType.Linked">**Linked**</td><td>3</td><td>This instance definition geometry was imported from another archive (m_source_archive) and is not embedded. If m_source_archive changes, the instance definition is automatically updated. If m_source_archive is not available, the instance definition is not valid. This does not save runtime memory. It may save a little disk space, but it is a foolish option requested by people who do not understand all the issues.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
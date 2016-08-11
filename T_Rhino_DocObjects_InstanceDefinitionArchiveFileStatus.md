# InstanceDefinitionArchiveFileStatus Enumeration
 

The archive file of a linked instance definition can have the following possible states. Use InstanceObject.ArchiveFileStatus to query a instance definition's archive file status.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum InstanceDefinitionArchiveFileStatus
```

**VB**<br />
``` VB
Public Enumeration InstanceDefinitionArchiveFileStatus
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionArchiveFileStatus.NotALinkedInstanceDefinition">**NotALinkedInstanceDefinition**</td><td>-3</td><td>The instance definition is not a linked instance definition.</td></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionArchiveFileStatus.LinkedFileNotReadable">**LinkedFileNotReadable**</td><td>-2</td><td>The instance definition's archive file is not readable.</td></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionArchiveFileStatus.LinkedFileNotFound">**LinkedFileNotFound**</td><td>-1</td><td>The instance definition's archive file cannot be found.</td></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionArchiveFileStatus.LinkedFileIsUpToDate">**LinkedFileIsUpToDate**</td><td>0</td><td>The instance definition's archive file is up-to-date.</td></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionArchiveFileStatus.LinkedFileIsNewer">**LinkedFileIsNewer**</td><td>1</td><td>The instance definition's archive file is newer.</td></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionArchiveFileStatus.LinkedFileIsOlder">**LinkedFileIsOlder**</td><td>2</td><td>The instance definition's archive file is older.</td></tr><tr><td /><td target="F:Rhino.DocObjects.InstanceDefinitionArchiveFileStatus.LinkedFileIsDifferent">**LinkedFileIsDifferent**</td><td>3</td><td>The instance definition's archive file is different.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
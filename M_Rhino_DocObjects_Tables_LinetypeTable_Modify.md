# LinetypeTable.Modify Method 
 

Modify linetype settings.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Modify(
	Linetype linetype,
	int index,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function Modify ( 
	linetype As Linetype,
	index As Integer,
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>linetype</dt><dd>Type: <a href="T_Rhino_DocObjects_Linetype">Rhino.DocObjects.Linetype</a><br />New linetype settings. This information is copied.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Zero based index of linetype to set.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, information message boxes pop up when illegal changes are attempted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful. false if linetype_index is out of range or the settings attempt to lock or hide the current linetype.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
# PlugIn.DocumentPropertiesDialogPages Method 
 

Override this function if you want to extend the document properties sections of the options dialog. This function is called whenever the user brings up the Options dialog.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void DocumentPropertiesDialogPages(
	RhinoDoc doc,
	List<OptionsDialogPage> pages
)
```

**VB**<br />
``` VB
Protected Overridable Sub DocumentPropertiesDialogPages ( 
	doc As RhinoDoc,
	pages As List(Of OptionsDialogPage)
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_Rhino_RhinoDoc">Rhino.RhinoDoc</a><br />document that the pages are set up for</dd><dt>pages</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(<a href="T_Rhino_UI_OptionsDialogPage">OptionsDialogPage</a>)<br />list of pages to add your custom options dialog page(s) to.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />
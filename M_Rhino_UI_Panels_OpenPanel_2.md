# Panels.OpenPanel Method (Guid, Type)
 

In Mac Rhino this will just call the version of OpenPanel that takes a class type Id. In Windows Rhino this will look for a dock bar with the specified Id and open or move the specified panel to that dock bar.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Guid OpenPanel(
	Guid dockBarId,
	Type panelType
)
```

**VB**<br />
``` VB
Public Shared Function OpenPanel ( 
	dockBarId As Guid,
	panelType As Type
) As Guid
```


#### Parameters
&nbsp;<dl><dt>dockBarId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Id of the dock bar hosting one or more panels.</dd><dt>panelType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Class type for the panel to open.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />Returns true if the

## See Also


#### Reference
<a href="T_Rhino_UI_Panels">Panels Class</a><br /><a href="Overload_Rhino_UI_Panels_OpenPanel">OpenPanel Overload</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />
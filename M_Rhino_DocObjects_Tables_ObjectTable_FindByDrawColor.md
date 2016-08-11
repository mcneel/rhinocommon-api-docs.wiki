# ObjectTable.FindByDrawColor Method 
 

Finds all objects whose draw color matches a given color.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject[] FindByDrawColor(
	Color drawColor,
	bool includeLights
)
```

**VB**<br />
``` VB
Public Function FindByDrawColor ( 
	drawColor As Color,
	includeLights As Boolean
) As RhinoObject()
```


#### Parameters
&nbsp;<dl><dt>drawColor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />The alpha value of this color is ignored.</dd><dt>includeLights</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if lights should be included.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>[]<br />An array of Rhino document objects. This array can be empty.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
# ObjectTable.AllObjectsSince Method 
 

Gets all the objects that have been added to the document since a given runtime serial number.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject[] AllObjectsSince(
	uint runtimeSerialNumber
)
```

**VB**<br />
``` VB
Public Function AllObjectsSince ( 
	runtimeSerialNumber As UInteger
) As RhinoObject()
```


#### Parameters
&nbsp;<dl><dt>runtimeSerialNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Runtime serial number of the last object not to include in the list.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>[]<br />An array of objects or null if no objects were added since the given runtime serial number.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />
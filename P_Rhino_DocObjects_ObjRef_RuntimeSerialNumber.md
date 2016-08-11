# ObjRef.RuntimeSerialNumber Property 
 

If > 0, then this is the value of a Rhino object's serial number field. The serial number is used instead of the pointer to prevent crashes in cases when the RhinoObject is deleted but an ObjRef continues to reference the Rhino object. The value of RuntimeSerialNumber is not saved in archives because it generally changes if you save and reload an archive.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public uint RuntimeSerialNumber { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property RuntimeSerialNumber As UInteger
	Get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ObjRef">ObjRef Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
# LicenseStatus.CheckOutExpirationDate Property 
 

The date and time the checked out license will expire. Note, this is only set if m_license_type = LicenceType.Standalone and if "limited license checkout" was enabled on the Zoo server. Note, date and time is in local time coordinates.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Nullable<DateTime> CheckOutExpirationDate { get; set; }
```

**VB**<br />
``` VB
Public Property CheckOutExpirationDate As Nullable(Of DateTime)
	Get
	Set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)

## See Also


#### Reference
<a href="T_Rhino_PlugIns_LicenseStatus">LicenseStatus Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />
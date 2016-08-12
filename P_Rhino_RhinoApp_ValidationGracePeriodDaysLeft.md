# RhinoApp.ValidationGracePeriodDaysLeft Property 
 

Returns number of days within which validation must occur. Zero when validation grace period has expired. Raises InvalidLicenseTypeException if LicenseType is one of: EvaluationSaveLimited EvaluationTimeLimited Viewer Unknown

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static int ValidationGracePeriodDaysLeft { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property ValidationGracePeriodDaysLeft As Integer
	Get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoApp">RhinoApp Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />
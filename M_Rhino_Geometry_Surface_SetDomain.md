# Surface.SetDomain Method 
 

Sets the domain in a direction.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public virtual bool SetDomain(
	int direction,
	Interval domain
)
```

**VB**<br />
``` VB
Public Overridable Function SetDomain ( 
	direction As Integer,
	domain As Interval
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>direction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0 sets first parameter's domain, 1 sets second parameter's domain.</dd><dt>domain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />A new domain to be assigned.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if setting succeeded, otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
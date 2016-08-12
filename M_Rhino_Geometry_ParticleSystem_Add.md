# ParticleSystem.Add Method 
 

Adds a particle to this ParticleSystem. A Particle can only be in one system at a time. If the Particle already exists in a different system, this function will return false. You should remove the particle from the other system first before adding it.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public virtual bool Add(
	Particle particle
)
```

**VB**<br />
``` VB
Public Overridable Function Add ( 
	particle As Particle
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>particle</dt><dd>Type: <a href="T_Rhino_Geometry_Particle">Rhino.Geometry.Particle</a><br />A particle to be added.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if this particle was added to the system or if is already in the system. false if the particle already exists in a different system.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_ParticleSystem">ParticleSystem Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />
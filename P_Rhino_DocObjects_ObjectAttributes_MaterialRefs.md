# ObjectAttributes.MaterialRefs Property 
 

If you are developing a high quality plug-in renderer, and a user is assigning a custom render material to this object, then add rendering material information to the MaterialRefs dictionary. Note to developers: As soon as the MaterialRefs dictionary contains items rendering material queries slow down. Do not populate the MaterialRefs dictionary when setting the MaterialIndex will take care of your needs.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public MaterialRefs MaterialRefs { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property MaterialRefs As MaterialRefs
	Get
```


#### Property Value
Type: <a href="T_Rhino_DocObjects_MaterialRefs">MaterialRefs</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ObjectAttributes">ObjectAttributes Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
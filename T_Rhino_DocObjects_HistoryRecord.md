# HistoryRecord Class
 

Provides a single bundling of information to be passed to Rhino when setting up history for an object.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.DocObjects.HistoryRecord<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class HistoryRecord : IDisposable
```

**VB**<br />
``` VB
Public Class HistoryRecord
	Implements IDisposable
```

The HistoryRecord type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord__ctor">HistoryRecord</a></td><td>
Initializes a new instance of the HistoryRecord class</td></tr></table>&nbsp;
<a href="#historyrecord-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_HistoryRecord_Handle">Handle</a></td><td>
Wrapped native C++ pointer to CRhinoHistory instance</td></tr></table>&nbsp;
<a href="#historyrecord-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_Finalize">Finalize</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetBool">SetBool</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetBools">SetBools</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetBrep">SetBrep</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetColor">SetColor</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetColors">SetColors</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetCurve">SetCurve</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetDouble">SetDouble</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetDoubles">SetDoubles</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetGuid">SetGuid</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetGuids">SetGuids</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetInt">SetInt</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetInts">SetInts</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetMesh">SetMesh</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetObjRef">SetObjRef</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetPoint3d">SetPoint3d</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetPoint3dOnObject">SetPoint3dOnObject</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetPoint3ds">SetPoint3ds</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetString">SetString</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetStrings">SetStrings</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetSurface">SetSurface</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetTransorm">SetTransorm</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetVector3d">SetVector3d</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_HistoryRecord_SetVector3ds">SetVector3ds</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#historyrecord-class">Back to Top</a>

## Remarks
To use this object, just pass it to a RhinoDoc.Add() method along with the needed geometry. Do not reuse this class for more than one history addition.

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />
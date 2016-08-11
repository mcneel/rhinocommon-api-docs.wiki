# Rhino.Input Namespace
 

Classes related to getting user input for things like points, objects, and numbers


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Input_RhinoGet">RhinoGet</a></td><td>
Base class for GetObject, GetPoint, GetSphere, etc. You will never directly create a RhinoGet but you will use its member functions after calling GetObject::GetObjects(), GetPoint::GetPoint(), and so on. Provides tools to set command prompt, set command options, and specify if the "get" can optionally accept numbers, nothing (pressing enter), and undo.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Input_GetBoxMode">GetBoxMode</a></td><td>
Enumerates all Box getter modes.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Input_GetResult">GetResult</a></td><td>
Possible results from GetObject.Get(), GetPoint.Get(), etc...</td></tr></table>&nbsp;

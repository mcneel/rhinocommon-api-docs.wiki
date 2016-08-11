# LOC.STR Method 
 


## Overload List
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_LOC_STR">STR(String)</a></td><td>
Strings that need to be localized should call this function. The STR function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.STR. The function is then replaced with a call to Localization.LocalizeString using a unique context ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_LOC_STR_1">STR(String, Object)</a></td><td>
Similar to <a href="http://msdn2.microsoft.com/en-us/library/fht0f5be" target="_blank">Format(String, Object)</a> function.</td></tr></table>&nbsp;
<a href="#loc.str-method">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_UI_LOC">LOC Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />
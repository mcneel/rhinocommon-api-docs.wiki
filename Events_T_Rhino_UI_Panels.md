# Panels Events
 

The <a href="T_Rhino_UI_Panels">Panels</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_UI_Panels_Closed">Closed</a></td><td>
This event is raised when a panel host is closed</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_UI_Panels_Show">Show</a></td><td>
This event is called when a panel is shown or hidden. This event will get raised multipThis times when the active document changes in Mac Rhino. It will called with show equal to false for the prevous active document and with show equal to true for the current document. When the event is raised with show equal to false it only means the document instace of the panel is not visible it does not mean the panel host has been closed. If you need to know when the panel host closes then subsribe to the Closed event.</td></tr></table>&nbsp;
<a href="#panels-events">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_UI_Panels">Panels Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />
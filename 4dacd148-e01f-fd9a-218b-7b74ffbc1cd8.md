# IWindow Properties
 

The <a href="c483de91-7b4f-478a-2a7f-582f5b68d117">IWindow</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="38cf6d1b-3dab-7fca-996f-6406268ca058">AcceptsInput</a></td><td>
Determines if user input is currently allowed to be typed and filled into the input buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="4271d92e-2b02-42b9-a60c-c7baa0a06029">CurrentForm</a></td><td>
Holds the current state which this Windows is in, a Windows will cycle through available states until it is finished and then detach.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="5e49dce2-ca9c-9069-1a52-12459ba941df">ShouldRemoveMode</a></td><td>
Determines if the game Windows should not be ticked if it is active but instead removed. The Windows when set to being removed will not actually be removed until the simulation attempts to tick it and realizes that this is set to true and then it will be removed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="8747d818-0bbe-0319-bff4-248565f88c26">UserData</a></td><td>
Intended to be overridden in abstract class by generics to provide method to return object that contains all the data for parent game Windows.</td></tr></table>&nbsp;
<a href="#iwindow-properties">Back to Top</a>

## See Also


#### Reference
<a href="c483de91-7b4f-478a-2a7f-582f5b68d117">IWindow Interface</a><br /><a href="124828a7-3644-9d4a-773d-aaddfd8bdd20">WolfCurses Namespace</a><br />
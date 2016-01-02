# WolfCurses.Form Namespace
 

Attached to windows, forms require you assign their parent window using an attribute so they can be reflected over during runtime.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_WolfCurses_Form_Form_1">Form(TData)</a></td><td>
Forms are attached to windows.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_WolfCurses_Form_FormFactory">FormFactory</a></td><td>
Keeps track of all the possible states a given game Windows can have by using attributes and reflection to keep track of which user data object gets mapped to which particular state.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_WolfCurses_Form_ParentWindowAttribute">ParentWindowAttribute</a></td><td>
Used to map game Windows states to their respective parent modes by Windows type enumeration value. All of this is done by the state factory which is called by the base simulation whom also keeps track of all the game modes in similar manner. After startup we will add to that data by telling what possible states may exist for a particular game Windows and what user data IModeInfo object will be created.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_WolfCurses_Form_IForm">IForm</a></td><td>
Defines interface for game mode state which can show data, accept input, add new game modes, set new state, and have user data custom per implementation.</td></tr></table>&nbsp;

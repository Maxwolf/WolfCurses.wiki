# InputForm(*T*) Methods
 

The <a href="T_WolfCurses_Form_Input_InputForm_1">InputForm(T)</a> generic type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_Form_Form_1_ClearForm">ClearForm</a></td><td>
Removes the current state from the active game Windows.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_Compare">Compare(Form(TData), Form(TData))</a></td><td>
When overridden in a derived class, performs a comparison of two objects of the same type and returns a value indicating whether one object is less than, equal to, or greater than the other.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_Compare_1">Compare(IForm, IForm)</a></td><td>
Compares two objects and returns a value indicating whether one is less than, equal to, or greater than the other.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_CompareTo">CompareTo(Form(TData))</a></td><td>
Compares the current object with another object of the same type.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_CompareTo_1">CompareTo(IForm)</a></td><td>
Compares the current object with another object of the same type.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_Equals">Equals(Form(TData))</a></td><td>
Indicates whether the current object is equal to another object of the same type.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_Equals_1">Equals(Form(TData), Form(TData))</a></td><td>
Determines whether the specified objects are equal.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_GetHashCode">GetHashCode()</a></td><td>
Serves as a hash function for a particular type.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_GetHashCode_1">GetHashCode(Form(TData))</a></td><td>
Returns a hash code for the specified object.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_Form_Input_InputForm_1_OnDialogPrompt">OnDialogPrompt</a></td><td>
Fired when dialog prompt is attached to active game Windows and would like to have a string returned.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_Form_Input_InputForm_1_OnDialogResponse">OnDialogResponse</a></td><td>
Fired when the dialog receives favorable input and determines a response based on this. From this method it is common to attach another state, or remove the current state based on the response.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_OnFormActivate">OnFormActivate</a></td><td>
Fired when the window is activated and or refocused after another window was removed from being on-top of it. Useful for re-initializing form data after something like a random event runs which might kill people or alter the vehicle inventory.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Input_InputForm_1_OnFormPostCreate">OnFormPostCreate</a></td><td>
Fired after the state has been completely attached to the simulation letting the state know it can browse the user data and other properties below it.
 (Overrides <a href="M_WolfCurses_Form_Form_1_OnFormPostCreate">Form(TData).OnFormPostCreate()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Input_InputForm_1_OnInputBufferReturned">OnInputBufferReturned</a></td><td>
Fired when the game Windows current state is not null and input buffer does not match any known command.
 (Overrides <a href="M_WolfCurses_Form_Form_1_OnInputBufferReturned">Form(TData).OnInputBufferReturned(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Input_InputForm_1_OnRenderForm">OnRenderForm</a></td><td>
Returns a text only representation of the current game Windows state. Could be a statement, information, question waiting input, etc.
 (Overrides <a href="M_WolfCurses_Form_Form_1_OnRenderForm">Form(TData).OnRenderForm()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_OnTick">OnTick</a></td><td>
Called when the simulation is ticked by underlying operating system, game engine, or potato. Each of these system ticks is called at unpredictable rates, however if not a system tick that means the simulation has processed enough of them to fire off event for fixed interval that is set in the core simulation by constant in milliseconds.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_SetForm">SetForm</a></td><td>
Creates and adds the specified type of state to currently active game Windows.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_ToString">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr></table>&nbsp;
<a href="#inputform(*t*)-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_WolfCurses_AttributeExtensions_ToDescriptionAttribute">ToDescriptionAttribute</a></td><td>
Attempts to grab description attribute from any object.
 (Defined by <a href="T_WolfCurses_AttributeExtensions">AttributeExtensions</a>.)</td></tr></table>&nbsp;
<a href="#inputform(*t*)-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_WolfCurses_Form_Input_InputForm_1">InputForm(T) Class</a><br /><a href="N_WolfCurses_Form_Input">WolfCurses.Form.Input Namespace</a><br />
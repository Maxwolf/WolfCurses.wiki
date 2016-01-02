# Form(*TData*) Class
 

Forms are attached to windows.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/cfttsh47" target="_blank">System.Collections.Generic.Comparer</a>(Form(*TData*))<br />&nbsp;&nbsp;&nbsp;&nbsp;WolfCurses.Form.Form(TData)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_WolfCurses_Form_Input_InputForm_1">WolfCurses.Form.Input.InputForm(T)</a><br />
**Namespace:**&nbsp;<a href="N_WolfCurses_Form">WolfCurses.Form</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class Form<TData> : Comparer<Form<TData>>, 
	IComparable<Form<TData>>, IEquatable<Form<TData>>, 
	IEqualityComparer<Form<TData>>, IForm, IComparer<IForm>, 
	IComparable<IForm>, ITick
where TData : new(), WindowData

```


#### Type Parameters
&nbsp;<dl><dt>TData</dt><dd>UserData type.</dd></dl>&nbsp;
The Form(TData) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_Form_Form_1__ctor">Form(TData)</a></td><td>
Initializes a new instance of the Form(TData) class. This constructor will be used by the other one</td></tr></table>&nbsp;
<a href="#form(*tdata*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Form_Form_1_AllowInput">AllowInput</a></td><td>
Determines if this dialog state is allowed to receive any input at all, even empty line returns. This is useful for preventing the player from leaving a particular dialog until you are ready or finished processing some data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Form_Form_1_InputFillsBuffer">InputFillsBuffer</a></td><td>
Determines if user input is currently allowed to be typed and filled into the input buffer.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_WolfCurses_Form_Form_1_ParentWindow">ParentWindow</a></td><td>
Current parent game Windows which this state is binded to and is doing work on behalf of.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Form_Form_1_UserData">UserData</a></td><td>
Intended to be overridden in abstract class by generics to provide method to return object that contains all the data for parent game Windows.</td></tr></table>&nbsp;
<a href="#form(*tdata*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_Form_Form_1_ClearForm">ClearForm</a></td><td>
Removes the current state from the active game Windows.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_Compare">Compare(Form(TData), Form(TData))</a></td><td>
When overridden in a derived class, performs a comparison of two objects of the same type and returns a value indicating whether one object is less than, equal to, or greater than the other.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2y07t0wt" target="_blank">Comparer(T).Compare(T, T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_Compare_1">Compare(IForm, IForm)</a></td><td>
Compares two objects and returns a value indicating whether one is less than, equal to, or greater than the other.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_CompareTo">CompareTo(Form(TData))</a></td><td>
Compares the current object with another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_CompareTo_1">CompareTo(IForm)</a></td><td>
Compares the current object with another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_Equals">Equals(Form(TData))</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_Equals_1">Equals(Form(TData), Form(TData))</a></td><td>
Determines whether the specified objects are equal.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_GetHashCode">GetHashCode()</a></td><td>
Serves as a hash function for a particular type.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_GetHashCode_1">GetHashCode(Form(TData))</a></td><td>
Returns a hash code for the specified object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_OnFormActivate">OnFormActivate</a></td><td>
Fired when the window is activated and or refocused after another window was removed from being on-top of it. Useful for re-initializing form data after something like a random event runs which might kill people or alter the vehicle inventory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_OnFormPostCreate">OnFormPostCreate</a></td><td>
Fired after the state has been completely attached to the simulation letting the state know it can browse the user data and other properties below it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_OnInputBufferReturned">OnInputBufferReturned</a></td><td>
Fired when the game Windows current state is not null and input buffer does not match any known command.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_OnRenderForm">OnRenderForm</a></td><td>
Returns a text only representation of the current game Windows state. Could be a statement, information, question waiting input, etc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_OnTick">OnTick</a></td><td>
Called when the simulation is ticked by underlying operating system, game engine, or potato. Each of these system ticks is called at unpredictable rates, however if not a system tick that means the simulation has processed enough of them to fire off event for fixed interval that is set in the core simulation by constant in milliseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_SetForm">SetForm</a></td><td>
Creates and adds the specified type of state to currently active game Windows.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_Form_1_ToString">ToString</a></td><td>
Returns a string that represents the current object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#form(*tdata*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_WolfCurses_AttributeExtensions_ToDescriptionAttribute">ToDescriptionAttribute</a></td><td>
Attempts to grab description attribute from any object.
 (Defined by <a href="T_WolfCurses_AttributeExtensions">AttributeExtensions</a>.)</td></tr></table>&nbsp;
<a href="#form(*tdata*)-class">Back to Top</a>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="N_WolfCurses_Form">WolfCurses.Form Namespace</a><br />
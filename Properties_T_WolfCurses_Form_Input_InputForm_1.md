# InputForm(*T*) Properties
 

The <a href="T_WolfCurses_Form_Input_InputForm_1">InputForm(T)</a> generic type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Form_Form_1_AllowInput">AllowInput</a></td><td>
Determines if this dialog state is allowed to receive any input at all, even empty line returns. This is useful for preventing the player from leaving a particular dialog until you are ready or finished processing some data.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_WolfCurses_Form_Input_InputForm_1_DialogType">DialogType</a></td><td>
Defines what type of dialog this will act like depending on this enumeration value. Up to implementation to define desired behavior.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Form_Input_InputForm_1_InputFillsBuffer">InputFillsBuffer</a></td><td>
Determines if user input is currently allowed to be typed and filled into the input buffer.
 (Overrides <a href="P_WolfCurses_Form_Form_1_InputFillsBuffer">Form(TData).InputFillsBuffer</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_WolfCurses_Form_Form_1_ParentWindow">ParentWindow</a></td><td>
Current parent game Windows which this state is binded to and is doing work on behalf of.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Form_Form_1_UserData">UserData</a></td><td>
Intended to be overridden in abstract class by generics to provide method to return object that contains all the data for parent game Windows.
 (Inherited from <a href="T_WolfCurses_Form_Form_1">Form(TData)</a>.)</td></tr></table>&nbsp;
<a href="#inputform(*t*)-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_WolfCurses_Form_Input_InputForm_1">InputForm(T) Class</a><br /><a href="N_WolfCurses_Form_Input">WolfCurses.Form.Input Namespace</a><br />
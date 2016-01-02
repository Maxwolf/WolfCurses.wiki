# Form(*TData*).Compare Method (Form(*TData*), Form(*TData*))
 

When overridden in a derived class, performs a comparison of two objects of the same type and returns a value indicating whether one object is less than, equal to, or greater than the other.

**Namespace:**&nbsp;<a href="N_WolfCurses_Form">WolfCurses.Form</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public override int Compare(
	Form<TData> x,
	Form<TData> y
)
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="T_WolfCurses_Form_Form_1">WolfCurses.Form.Form</a>(<a href="T_WolfCurses_Form_Form_1">*TData*</a>)<br />The first object to compare.</dd><dt>y</dt><dd>Type: <a href="T_WolfCurses_Form_Form_1">WolfCurses.Form.Form</a>(<a href="T_WolfCurses_Form_Form_1">*TData*</a>)<br />The second object to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A signed integer that indicates the relative values of *x* and *y*, as shown in the following table.Value Meaning Less than zero *x* is less than *y*.Zero *x* equals *y*.Greater than zero *x* is greater than *y*.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/xh5ks3b3" target="_blank">IComparer(T).Compare(T, T)</a><br />

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_Form_Form_1">Form(TData) Class</a><br /><a href="Overload_WolfCurses_Form_Form_1_Compare">Compare Overload</a><br /><a href="N_WolfCurses_Form">WolfCurses.Form Namespace</a><br />
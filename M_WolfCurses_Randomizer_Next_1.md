# Randomizer.Next Method (Int32)
 

Returns a nonnegative random number less than the specified maximum.

**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public int Next(
	int maxValue
)
```


#### Parameters
&nbsp;<dl><dt>maxValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The exclusive upper bound of the random number to be generated. *maxValue* must be greater than or equal to zero.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A 32-bit signed integer greater than or equal to zero, and less than *maxValue*; that is, the range of return values ordinarily includes zero but not *maxValue*. However, if *maxValue* equals zero, *maxValue* is returned.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*maxValue* is less than zero.</td></tr></table>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_Randomizer">Randomizer Class</a><br /><a href="Overload_WolfCurses_Randomizer_Next">Next Overload</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />
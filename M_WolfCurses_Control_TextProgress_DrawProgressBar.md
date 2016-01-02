# TextProgress.DrawProgressBar Method 
 

Creates text progress bar based on input parameters at specified value with inputted character as progress character.

**Namespace:**&nbsp;<a href="N_WolfCurses_Control">WolfCurses.Control</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static string DrawProgressBar(
	int value,
	int maxValue,
	int barSize
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Current value of the progress bar, should with within range of max value.</dd><dt>maxValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum value that the progress bar can be.</dd><dt>barSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total size of the progress bar.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_Control_TextProgress">TextProgress Class</a><br /><a href="N_WolfCurses_Control">WolfCurses.Control Namespace</a><br />
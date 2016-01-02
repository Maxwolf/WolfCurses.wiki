# Window(*TCommands*, *TData*).CurrentForm Property 
 

Holds the current state which this Windows is in, a Windows will cycle through available states until it is finished and then detach.

**Namespace:**&nbsp;<a href="124828a7-3644-9d4a-773d-aaddfd8bdd20">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public IForm CurrentForm { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property CurrentForm As IForm
	Get
```

**C++**<br />
``` C++
public:
virtual property IForm^ CurrentForm {
	IForm^ get () sealed;
}
```

**F#**<br />
``` F#
abstract CurrentForm : IForm with get
override CurrentForm : IForm with get
```


#### Property Value
Type: <a href="187b0a1d-bbd3-8817-7aa2-2d48e8ce08fe">IForm</a>

#### Implements
<a href="4271d92e-2b02-42b9-a60c-c7baa0a06029">IWindow.CurrentForm</a><br />

## See Also


#### Reference
<a href="fc7bb610-b01c-7037-cfc4-4ed06652b27c">Window(TCommands, TData) Class</a><br /><a href="124828a7-3644-9d4a-773d-aaddfd8bdd20">WolfCurses Namespace</a><br />
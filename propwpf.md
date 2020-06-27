This snippet creates a WPF MVVM-style property with a backing field and property changed event trigger.

To use type `propwpf` and hit "Tab" twice.
<br/>The following code will be created:

```
private $Type$ $VariableName$;

public $Type$ $VariableName$
{
	get => $VariableName$;
	set
	{
		if ($VariableName$ != value)
		{
		  $VariableName$ = value;
		  OnPropertyChanged("$VariableName$");
		}
	}
}
```

Where you will be prompted to enter a value for both `$Type$` and `$VariableName$`, each being the type and name of the variable, respectively.
<br/>Due to technical limitations you will have to manually change the field's name, afterwards (because it will be identical to the property's).

It is expected that your class will have an `OnPropertyChanged("VariableName")` method with a similar definiton:
<br/>`void OnPropertyChanged(string propertyName) => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName))`
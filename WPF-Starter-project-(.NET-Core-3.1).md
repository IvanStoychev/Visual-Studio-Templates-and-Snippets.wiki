This is a starter scaffold of a WPF MVVM .NET Core 3.1 project, having folders for models, views, viewmodels and "utility", which houses a [RelayCommand.cs][1] and a [ViewModelLocator.cs][2]. Apart from this it's a standard WPF project.

Basically this creates a standard "WPF app (.NET Core)" project with the aforementioned folders defined and adds a [RelayCommand][1] class and [ViewModelLocator][2] class to the "Utility" folder.

**Note!** One catch is that project templates are set to target the framework used to create them. Meaning after creating a project with this template you'd have to manually change which framework it uses, unless you want it to be .NET Core 3.1 .

[1]: https://github.com/IvanStoychev/Visual-Studio-Templates-and-Snippets/wiki/RelayCommand
[2]: https://github.com/IvanStoychev/Visual-Studio-Templates-and-Snippets/wiki/ViewModelLocator
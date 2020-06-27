This class allows your views to automatically find their related viewmodels.

To be used your views and viewmodels need to follow standard MVVM naming conventions and you need to add `ViewModelLocator.AutoWireViewModel="true"` to the XAML of the views.

The code this template creates is the same as in this [gist][1], having only its name replaced with the name you enter on creation and using your project's namespace.

The complete template code is below:

```
using System;
using System.ComponentModel;
using System.Windows;

namespace $rootnamespace$
{
    /// <summary>
    /// Locates and "marries" views to their corresponding viewmodels,
    /// provided they follow the standard naming convention.
    /// </summary>
    public static class $safeitemname$
    {
        public static bool GetAutoWireViewModel(DependencyObject obj)
        {
            return (bool)obj.GetValue(AutoWireViewModelProperty);
        }

        public static void SetAutoWireViewModel(DependencyObject obj, bool value)
        {
            obj.SetValue(AutoWireViewModelProperty, value);
        }

        // Using a DependencyProperty as the backing store for AutoWireViewModel.  This enables animation, styling, binding, etc...
        public static readonly DependencyProperty AutoWireViewModelProperty =
            DependencyProperty.RegisterAttached("AutoWireViewModel", typeof(bool), typeof($safeitemname$), new PropertyMetadata(false, AutoWireViewModelChanged));

        private static void AutoWireViewModelChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
        {
            if (DesignerProperties.GetIsInDesignMode(d)) return;
            var viewType = d.GetType();
            var viewTypeName = viewType.FullName;
            var viewModelTypeName = viewTypeName.Replace("View", "ViewModel");
            var viewModelType = Type.GetType(viewModelTypeName);
            var viewModel = Activator.CreateInstance(viewModelType);
            ((FrameworkElement)d).DataContext = viewModel;
        }
    }
}
```

Where `$safeitemname$` will be replaced by the name you chose for the file and `$rootnamespace$` by your namespace.

Basically this works by taking the fully qualified name of the view that's calling it and replacing "View" in its name with "ViewModel" and setting that as its data context.

[1]: https://gist.github.com/IvanStoychev/012a73574cb22bb847d4cb9cb9568aaf#file-viewmodellocator-cs
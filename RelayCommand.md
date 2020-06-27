This is an implementation of the ICommand interface, allowing definition of the method to be executed on call and, optionally, a function which defines whether the command can be called.

The code this template creates is the same as in this [gist][1], having only its name replaced with the name you enter on creation and using your project's namespace.

The complete template code is below:

```
using System;
using System.Windows.Input;

namespace $rootnamespace$
{
    /// <summary>
    /// An <see cref="ICommand"/> implementation, providing the basic functionalities of
    /// invoking a command and, optionally, providing a check whether it can be executed.
    /// </summary>
    public class $safeitemname$ : ICommand
    {
        /// <summary>
        /// The method that will be executed.
        /// </summary>
        readonly Action targetExecuteMethod;

        /// <summary>
        /// A function that returns a boolean, indicating if the command can be executed.
        /// </summary>
        readonly Func<bool> targetCanExecuteMethod;

        /// <summary>
        /// Creates a new instance of the class that can always be executed and calls the
        /// given "executeMethod" when done so.
        /// </summary>
        /// <param name="executeMethod">The <see cref="Action"/> to call on execution.</param>
        public $safeitemname$(Action executeMethod)
        {
            targetExecuteMethod = executeMethod;
        }

        /// <summary>
        /// Creates a new instance of the class that uses the given "canExecuteMethod" to
        /// determine if the command can be executed and calls the given "executeMethod" on execution.
        /// </summary>
        /// <param name="executeMethod">The <see cref="Action"/> to call on execution.</param>
        /// <param name="canExecuteMethod">The function whose return value determines if the command can be executed</param>
        public $safeitemname$(Action executeMethod, Func<bool> canExecuteMethod)
        {
            targetExecuteMethod = executeMethod;
            targetCanExecuteMethod = canExecuteMethod;
        }

        /// <summary>
        /// Raises an event that checks if the command can execute in its current state.
        /// </summary>
        public void RaiseCanExecuteChanged()
        {
            CanExecuteChanged(this, EventArgs.Empty);
        }

        // Beware - should use weak references if command instance lifetime is longer than lifetime of UI objects that get hooked up to command
        // Prism commands solve this in their implementation
        public event EventHandler CanExecuteChanged = delegate { };

        public bool CanExecute(object parameter)
        {
            if (targetCanExecuteMethod != null)
                return targetCanExecuteMethod();

            if (targetExecuteMethod != null)
                return true;

            return false;
        }

        public void Execute(object parameter)
        {
            targetExecuteMethod?.Invoke();
        }
    }

    /// <summary>
    /// An <see cref="ICommand"/> implementation, providing the basic functionalities of
    /// invoking a command and, optionally, providing a check whether it can be executed.
    /// </summary>
    public class $safeitemname$<T> : ICommand
    {
        /// <summary>
        /// The method that will be executed.
        /// </summary>
        Action<T> targetExecuteMethod;

        /// <summary>
        /// A function that returns a boolean, indicating if the command can be executed.
        /// </summary>
        Func<T, bool> targetCanExecuteMethod;

        /// <summary>
        /// Creates a new instance of the class that can always be executed and calls the
        /// given "executeMethod" when done so.
        /// </summary>
        /// <param name="executeMethod">The <see cref="Action{T}"/> to call on execution.</param>
        public $safeitemname$(Action<T> executeMethod)
        {
            targetExecuteMethod = executeMethod;
        }

        /// <summary>
        /// Creates a new instance of the class that uses the given "canExecuteMethod" to
        /// determine if the command can be executed and calls the given "executeMethod" on execution.
        /// </summary>
        /// <param name="executeMethod">The <see cref="Action{T}"/> to call on execution.</param>
        /// <param name="canExecuteMethod">The function whose return value determines if the command can be executed</param>
        public $safeitemname$(Action<T> executeMethod, Func<T, bool> canExecuteMethod)
        {
            targetExecuteMethod = executeMethod;
            targetCanExecuteMethod = canExecuteMethod;
        }

        /// <summary>
        /// Raises an event that checks if the command can execute in its current state.
        /// </summary>
        public void RaiseCanExecuteChanged()
        {
            CanExecuteChanged(this, EventArgs.Empty);
        }

        public bool CanExecute(object parameter)
        {
            if (targetCanExecuteMethod != null)
            {
                T tparam = (T)parameter;
                return targetCanExecuteMethod(tparam);
            }

            if (targetExecuteMethod != null)
                return true;

            return false;
        }

        // Beware - should use weak references if command instance lifetime is longer than lifetime of UI objects that get hooked up to command
        // Prism commands solve this in their implementation
        public event EventHandler CanExecuteChanged = delegate { };

        public void Execute(object parameter)
        {
            targetExecuteMethod?.Invoke((T)parameter);
        }
    }
}
```

Where `$safeitemname$` will be replaced by the name you chose for the file and `$rootnamespace$` by your namespace.

As you see there is a generic and non-generic version of the code. The generic version is used when you need a result returned from the command execution.

* The "RaiseCanExecuteChanged" method checks if the command can be executed.
<br/>It needs to be called every time there is a change in the conditions which dictate whether the command can be executed, or it is possible that such a change has occurred or you need to make sure the command can or can not be executed at some moment.
<br/><br/>This method sort of "refreshes" whether execution is possible, since if the condition, which dictates that, changes that change in condition will not be automatically reflected on the UI.

* The "Execute" method of this class calls the Action defined in its construction.

* "CanExecute" method will call the function provided in the class construction, which should return a boolean indicating whether the command can be executed or not. If no function was provided this method will always return "true" if the Action to be executed isn't null.


[1]: https://gist.github.com/IvanStoychev/012a73574cb22bb847d4cb9cb9568aaf#file-relaycommand-cs
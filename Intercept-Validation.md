Intercepting validation allows you to use an existing validation rule, such as `ValidateNumberIsGreaterThan` and perform an extra step of validation once the validation rule completes. If the validation rule fails, the failure message is provided. If the validation rule passes, then the interception method is given null.

    public class Bank
    {
        public const decimal MinimumBalance = 2000M;

        [ValidateObjectHasValue(
            FailureMessage = "The bank must be open.",
            ValidationMessageType = typeof(ValidationErrorMessage),
            InterceptionDelegate = "Validate its not sunday")]
        public bool IsOpen { get; set; }

        [ValidationCustomHandlerDelegate(DelegateName = "Validate its not sunday")]
        public IValidationMessage IsOpenValidationIntercept(IValidationMessage failureMessage, PropertyInfo property)
        {
            // Is Open is allowed to be false on Sundays.
            if (DateTime.Now.DayOfWeek == DayOfWeek.Sunday)
            {
                return null;
            }

            // It's not sunday, so return the failure message generated
            // by the attribute.
            return failureMessage;
        }
    }

In the example above, when the validation is completed on IsOpen, it will invoke the `IsOpenValidationIntercept` method so that we can perform an extra step. Since it is not always true that a false value should cause a failing validation, we want to account for that. Previously, you would need to perform all of the validation in a custom handler. Now you can intercept existing validation and modify the results before sending it back to the IValidatable implementation.
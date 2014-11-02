### Matching values

# Cross-property dependency comparisons

Some validation rule attributes support comparison rather than just valid values. For instance, we can perform a comparison with a `ValidateNumberIsGreaterThan` rule to ensure a property has a value that is at least equal to another properties value. To demonstrate, lets create a bank and user model.

    public class Bank
    {
        public const decimal MinimumBalance = 2000M;

        public bool IsOpen {get;set;}
    }

    public class User : ValidatableBase, INotifyPropertyChanged
    {
        [ValidateNumberIsGreaterThan(
            ComparisonProperty = "Account.MinimumBalance",
            FailureMessage = "You can not withdraw anymore, you must maintain a minimum balance.",
            ValidationMessageType = typeof(ValidationWarningMessage),
            ValidateIfMemberValueIsValid = "Account.IsOpen"]
        public decimal CurrentBalance { get; set; }

        public Bank Account {get;set;}
    }

In this final example, you can see that the CurrentBalance will only validate if the user has an open account. If they do, then we validate to make sure that their CurrentBalance property is greater than the banks required minimum balance. Having the ability to validate a properties value against another property rather than just having static validation values provides you with a huge level of flexibility.

Note that only the ValidateNumber and ValidateString series of validation rules support this.
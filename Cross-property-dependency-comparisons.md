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

Note that only the ValidateNumber and ValidateString series of validation rules support this. Comparing against other properties is expensive, relative to standard validation with no comparisons, as it uses reflection. There is no limit to how deep you can go. You may access `this.Account.Bank.TransactionHistory.LastTransaction.Receipt.AmountPaid` and the validation rule will walk the object hierarchy and find the property, then compare. The deeper the hierarchy, the slower the validation will perform as it uses reflection to drill down the tree.
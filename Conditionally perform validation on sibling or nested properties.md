# Conditionally perform validation on sibling/nested properties

Often times you will need to perform validation only if another property is valid in some way. An example would be a Password Confirmation property. You don't want to run validation on this property until a Password property has some kind of value assigned to it.

Let's take a look at a User model containing a Password and PasswordConfirmation property.

    public string Password
    {
        get
        {
            return this.password;
        }

        set
        {
            this.password = value;
            this.OnPropertyChanged("Password");
        }
    }

    public string PasswordConfirmation
    {
        get
        {
            return this.passwordConfirmation;
        }

        set
        {
            this.passwordConfirmation = value;
            this.OnPropertyChanged("PasswordConfirmation");
        }
    }

We can decorate the Password property with a couple of attributes, ensuring that it's within a given range.

    [ValidateStringIsGreaterThan(GreaterThanValue = 6,
        ValidateIfMemberValueIsValid = "Email",
        FailureMessage = "Password must be greater than 6 characters.",
        ValidationMessageType = typeof(ValidationErrorMessage))]
    [ValidateStringIsLessThan(LessThanValue = 20,
        ValidateIfMemberValueIsValid = "Email",
        FailureMessage = "Password must be less than 20 characters.",
        ValidationMessageType = typeof(ValidationErrorMessage))]
    public string Password
    {
        get
        {
            return this.password;
        }

        set
        {
            this.password = value;
            this.OnPropertyChanged("Password");
        }
    }

If the user has yet to enter a password, we don't want the password confirmation property to fire yet, so we use the `ValidateIfMemberValueIsValid` property on the validation rules to facilitate this.

    [ValidateWithCustomHandler(
        DelegateName = "PasswordsAreEqual",
        ValidateIfMemberValueIsValid = "Password",
        ValidationMessageType = typeof(ValidationErrorMessage),
        FailureMessage = "Passwords do not match!")]
    public string PasswordConfirmation
    {
        get
        {
            return this.passwordConfirmation;
        }

        set
        {
            this.passwordConfirmation = value;
            this.OnPropertyChanged("PasswordConfirmation");
        }
    }

In this case, the PasswordConfirmation validation will be skipped until the Password property contains a value.

The `ValidateIfMemberValueIsValid` checks the following conditions:

- bool
    - false = invalid
    - true = valid
- string
    - Null = invalid
    - Empty = invalid
    - Length > 0 = valid
- IEnumerable<T>
    - Empty = invalid
    - Null = invalid
    - Count > 0 = valid
- short, int, long, float, double and decimal
    - value is zero = invalid
    - value > 0 = valid

### Nested properties

You can use nested properties as well. Assume we have a Bank and a User model, with the User having a Bank property.

    public class Bank
    {
        public decimal Funds { get; set; }
    }

    public class User : ValidatableBase, INotifyPropertyChanged
    {
        public Bank Account { get; set; }

        [ValidateObjectHasValue(
            ValidateIfMemberValueIsValid = "Account.Funds",
            FailureMessage = "You do not have sufficient funds!",
            ValidationMessageType = typeof(ValidationWarningMessage))]
        public bool CanSpendMoney { get; set; }
    }

As you can see, the `CanSpendMoney` property will not have any validation performed until the Account.Funds property has a value greater than 0. We can also inverse this by prepending a `!` in the `ValidateIfMemberValueIsValid` parameter.

    public class User : ValidatableBase, INotifyPropertyChanged
    {
        public Bank Account { get; set; }

        [ValidateObjectHasValue(
            ValidateIfMemberValueIsValid = "!Account.Funds",
            FailureMessage = "You do not have sufficient funds!",
            ValidationMessageType = typeof(ValidationWarningMessage))]
        public bool HasZeroMoney { get; set; }
    }

By checking `!Account.Funds`, the Account.Funds validation is inversed. Instead of checking if the funds are greater than zero, we now check if the funds are equal to zero. If that is true, then we perform validation on the HasZeroMoney property.
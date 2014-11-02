### Model validation with Attributes & custom method delegates

The ValidatableBase API uses validation rule attributes as the primary means of performing validation. there are times however when you need to perform validation that is a little more complex and the attributes can't satisfy the requirements you have. ValidatableBase supports this in a couple of ways, one is by using validation rule delegates. 

Let's modify our User model from the [[previous document on basic validation|https://github.com/scionwest/ValidatableBase/wiki/Basic-Model-Validation-With-Attributes]]. While it's a bad practice, let's go ahead and require that special characters can't be used in the users password. We want to use a regular expression to do this. Since ValidatableBase doesn't ship with a validation rule that supports regular expressions yet, we will use a delegate to handle this. We can do that using the `ValidateWithCustomHandler` validation rule.

    [ValidateWithCustomHandler(
        DelegateName = "IsPasswordCorrectlyFormatted",
        FailureMessage = "Passwords can not use special characters",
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

    [ValidationCustomHandlerDelegate(DelegateName = "IsPasswordCorrectlyFormatted")]
    private IValidationMessage ValidatePasswordFormat(IValidationMessage failureMessage, PropertyInfo property)
    {
        string regExp = @"^[a-zA-Z0-9\s]+$";

        return Regex.IsMatch(this.Password, regExp) 
            ? null 
            : failureMessage;
    }

Since the `ValidatePasswordFormat` method is associated to the property via the `ValidateWithCustomHandler` validation rule, we can ensure that the custom validation will run everytime we validate the model.

If you find yourself needing to perform the same kind of custom validation repeatedly, it might be a good candidate for creating a custom validation rule attribute that can be re-used. Using the `ValidationWithCustomHandler` attribute is meant to be used for one-time only validation methods.
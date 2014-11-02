# Custom model validation without Attributes

The ValidatableBase 1.0 API originally used standard methods within the model to perform validation. Now that the attribute based validation rule system exists, including the `ValidateWithCustomHandler` attribute, this feature will rarely need to be used. There might be times however where you need to perform validation independently of the validation rules associated with the models properties. Perhaps you need to daisy chain complex validation pieces together or you want to perform cross-property validation within the model. In order to facilitate this, you must use the `ValidateProperty()` method along with overriding the `ValidateAll()` method.

### Preparing the model

In order to use attribute-free validation, we need to override the `ValidateAll()` method first. This ensures we have control within the model of how the validation takes place. Since `ValidateAll()` only runs through the attributes associated with the model, we need to invoke our custom methods manually.

    public string Email
    {
        get
        {
            return this.email;
        }

        set
        {
            this.email = value;
            this.OnPropertyChanged("Email");
        }
    }

    public override void ValidateAll()
    {
        base.ValidateAll();
    }

### Custom validation method

Now we need a method that will validate our model. In this example, we are just going to ensure the email property is not equal to the password property in order to keep things simple. We have a simple method that does the check, then within our `ValidateAll()` method we invoke a variation of `ValidateProperty()` that accepts a method delegate.

    public override void ValidateAll()
    {
        base.ValidateAll();
        this.ValidateProperty(
            this.ValidatePasswordIsNotEqualToEmail,
            new ValidationErrorMessage("Password can not be the same as your email."),
            "Password");
    }

    public bool ValidatePasswordIsNotEqualToEmail()
    {
        return this.Email.Equals(this.password);
    }

The base class will go ahead and validate all of the properties containing validation rule attributes. Once completed, our custom method validation is performed. Daisy chaining a series of methods together for complex logic checking can be done using this approach. You can stack several validation rules on-top of each other on properties, but you can't daisy chain them together so that they depend on the results of the previous validation rule. Using custom validation methods in this manor allows you to circumvent that restriction.

Now when your view model calls `AppUser.ValidateAll()`, your standard validation will take place along with your custom validation.
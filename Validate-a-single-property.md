### Validate a single property

There are cases where you don't need to perform validation across your entire model. In all of the documentation up to this point, we have used the `ValidateAll()` method on the models. This makes validation really simple when validating your models on save. This can be problematic when performing validation on a single property when a UI element loses focus.

Take for example our User model, which contains an `Email` and a `Password` property. If the we designed the app with a `ValidateAll()` invocation happening when the user tabbed out of the Email textbox, then the password validation would immediately fail. This isn't ideal, because you don't want to prematurely fail UI elements that the user has not had a chance to mess up yet. We can solve this with per-property validation.

### Setting up per-property validation

Luckily for us, this requires zero modification to our model. We just need to change how we invoke validation from the view model. We can do that by registering to the PropertyChanged event handler on the model, then firing validation when the handler is invoked via the `ValidateProperty()` method.

        public MainPageViewModel()
        {
            this.AppUser = new User();
            this.AppUser.PropertyChanged += (sender, args) => this.AppUser.ValidateProperty(args.PropertyName); 
        }

Now anytime that the model has a property changed, the view model will be notified and will invoke validation on that property only.

When using `ValidateProperty(propertyName)`, ensure the property name you provide is validatable. In the above example, everything works fine because all of the models properties have validation rules. If we were to add a new property that did not contain any validation, then when the property was changed and ValidateProperty was invoked, an `ArgumentException` would be thrown.

### In-model, per-property validation

Another option is to have the model self-validate. This is the safest method, as the view model no longer needs to worry about whether or not the property passed in to `ValidateProperty()` is validatable or not. This approach requires updating the model. For the example, we will update the `Email` property.

    [ValidateObjectHasValue(
        FailureMessage = "E-Mail can not be left blank.",
        ValidationMessageType = typeof(ValidationErrorMessage))]
    public string Email
    {
        get
        {
            return this.email;
        }

        set
        {
            this.email = value;
            this.ValidateProperty("Email");
            this.OnPropertyChanged("Email");
        }
    }

Now every-time the property is changed, the validation logic will run. Your view model can be notified of validation changes made to the model via [[handling the `ValidationChanged`|https://github.com/scionwest/ValidatableBase/wiki/Receive-validation-changed-event-notifications]] event or it can just [[check upon saving|https://github.com/scionwest/ValidatableBase/wiki/Check-if-model-has-validation-errors]] if there are validation messages or not.
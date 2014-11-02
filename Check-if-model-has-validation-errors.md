### Check if model has validation errors

As demonstrated in the [[Basic Model Validation with Attributes|https://github.com/scionwest/ValidatableBase/wiki/Basic-Model-Validation-With-Attributes#performing-the-validation]] documentation, you can check if an object has any validation messages. Any time a validation message is added to an object, it indicates that the property that caused the message to be generated has failed its validation.

You can check if there are any validation messages (again, which indicates failure) like this:

    this.AppUser.ValidateAll();
    bool validationFailed = this.AppUser.HasValidationMessages();

You may also check if validation failed on a specific property, rather than the entire model.

    this.AppUser.ValidateAll();
    bool validationFailed = this.AppUser.HasValidationMessages("Password");

Since there are different types of validation failures, such as errors, warnings and informative failures, the ValidatableBase API lets you check for a specific type of validation message. You can do this using a generic and a non-generic method.

    this.AppUser.ValidateAll();
    bool validationFailed = this.AppUser.HasValidationMessages(typeof(ValidationErrorMessage));

or on a specific property

    this.AppUser.ValidateAll();
    bool validationFailed = this.AppUser.HasValidationMessages(typeof(ValidationErrorMessage), "Email");

The generic method works just like the non-generic. If you invoke it parameterless, then it checks all of the properties, otherwise you can perform the request against a specific property.

    this.AppUser.ValidateAll();
    bool validationFailed = this.AppUser.HasValidationMessages<ValidationWarningMessage>("Email");

You can conditionally perform actions based on what validation messages the object contains. If you have a need for additional validation messages, you can create them by implementing `IValidationMessage`
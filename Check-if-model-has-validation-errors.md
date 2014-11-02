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

### Handling validation errors
You can conditionally perform actions based on what validation messages the object contains and what property the message is associated with. 

In this example, we perform validation, then check if there are any validation messages at all. If there are, we fetch all of the messages and check them using the `GetValidationMessages()` method. This method will return a Dictionary with the Key representing the property name. The values will be a collection of validation failure messages.

    this.AppUser.ValidateAll();
    if (this.AppUser.HasValidationMessages<ValidationErrorMessage>())
    {
        Dictionary<string, IEnumerable<IValidationMessage>> failures = this.AppUser.GetValidationMessages();

        if (failures.ContainsKey("Password"))
        {
            // Do something.
        }
        else if (failures.ContainsKey("Email"))
        {
            // Do something
        }

        // Otherwise we don't care about the other properties. Ignore.
    }

If you have a need for additional validation messages, you can create them by implementing `IValidationMessage`

It is also guaranteed that the collection will always contain the keys associated to all of the properties that have validation attributes. So you can also do something like this:

    this.AppUser.ValidateAll();
    if (this.AppUser.HasValidationMessages<ValidationErrorMessage>("Email"))
    {
        Dictionary<string, IEnumerable<IValidationMessage>> failures = this.AppUser.GetValidationMessages();

        foreach(var message in failures["Password"])
        {
            // Log failure to database.
        }
    }

Since the Password property has validation rule attributes, you won't need to check if the key exists. The `ValidatableBase` class takes care of ensuring a key is always present for each property that validation is performed on. The keys are generated upon instancing the object, so you can safely access them (or bind) to them immediately.

Lastly, just like the `HasValidationMessages` method, the `GetValidationMessages` contains an optional parameter for specifying what property you want the messages for.

    var failures = this.AppUser.GetValidationMessages("Email");
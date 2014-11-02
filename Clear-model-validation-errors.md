# Clear model validation errors

Just like we have the [[ability to see what validation messages a model|https://github.com/scionwest/ValidatableBase/wiki/Check-if-model-has-validation-errors]] has, we have the option to clear them out.

### Clearing all messages.

The easiest method is to just clear out all of the validation messages on a model, which can be done with the `RemoveValidationMessages()` method.

    // Perform validation on the user's built in validation.
    this.AppUser.ValidateAll();

    // Do Stuff
    if (this.AppUser.HasValidationMessages())
    {
        // Handle
    }

    // clear messages
    this.AppUser.RemoveValidationMessages();

### Clear per-property validations

There are cases where you might want to clear a specific properties validation messages out. You can do so by supplying the optional property name parameter.

    // Perform validation on the user's built in validation.
    this.AppUser.ValidateAll();

    // Do Stuff
    if (this.AppUser.HasValidationMessages("Password"))
    {
        // Handle
    }

    // clear messages
    this.AppUser.RemoveValidationMessages("Password");

### Removing individual messages per-property

Lastly, if a property has several validation messages and you only want to clear a specific one, you can do so using the `RemoveValidationMessage()` method. In the following example, we iterate over the collection of messages in that property, handle them then clear them. If handling the failure succeeded, you can remove it, otherwise leave it in place.

    // Perform validation on the user's built in validation.
    this.AppUser.ValidateAll();

    // Do Stuff
    if (this.AppUser.HasValidationMessages("Email"))
    {
        foreach(IValidationMessage message in this.AppUser.GetValidationMessages()["Email"])
        {
            // Handle failure...


            // clear messages
            this.AppUser.RemoveValidationMessage(message, "Email");
        }
    }
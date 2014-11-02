# Receive validation changed event notifications

There are times where a model might be self-validating, such as when a property within the model was changed. When this happens, you might want your view model to become aware of the changes made to the models validation. You can register to the models `ValidationChanged` to facilitate this.

            this.AppUser = new User();
            this.AppUser.ValidationChanged += (sender, args) =>
                {
                    if (args.ChangedProperty == "Password")
                    {
                        foreach(IValidationMessage msg in args.ValidationMessages)
                        {
                            // Handle.
                        }
                    }
                };

When a validation is changed within the model, you will be given a collection of validation messages associated currently associated with the property that had validation changed on. You are only given a snapshot of the current collection of messages in the model and not any of the messages that were removed. If you need to track what messages were removed, your view model will need to facilitate that by storing references to the removed messages and comparing the new collection to the old.
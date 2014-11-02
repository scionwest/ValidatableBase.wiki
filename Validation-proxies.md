# Validation proxies

A validation proxy allows you to perform your own validation on behalf of another object. You may provide a proxy when calling the `ValidateProperty()` method with a Func<bool> delegate or the `PerformValidation()` method.

There are a couple of caveats with this. The first is that the proxy is not guaranteed to have the properties registered with itself, so accessing the proxies validation messages by key is not safe. The second is that there is no tracking of where the validation errors came from on the proxy. If you are data-bound to the proxy and new validation errors arrive because of an invocation by proxy, the proxy will just receive the errors, and not know from whom.

To validate by proxy, you just provide a proxy as an optional parameter.

    var child = new User();
    var parent = new User();

    child.ValidateProperty(
        () => string.IsNullOrEmpty(child.Email),
        new ValidationErrorMessage("Email can not be empty"),
        "Email",
        parent);

In this scenario, the childs email property validation will be handed to the parent user. If the childs email validation fails, the failure messages are added to the parent user and not the childs.
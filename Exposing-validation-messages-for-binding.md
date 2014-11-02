# Exposing validation messages for binding

Since Portable Class Libraries do not support `ObservableCollection<T>` types, the internal collection of validation messages is a `Dictionary<string, IEnumerable<IValidationMessage>>`. The dictionary key is the property name, while the value is an enumerable of messages. You can request a reference to the messages by using the `GetValidationMessages()` method, which returns a dictionary back.

If you want to data-bind in a WPF or Universal App to the validation message collection, you must expose it as an `ObservableCollection<T>` so that the view can be updated as messages come and go. To do this, you can subscribe to the `ValidationChanged` event and updated a collection of validation messages in your view model as they are changed in the underlying model.

    public MainPageViewModel()
    {
        this.AppUser = new User();

        this.AppUser.ValidationChanged += (sender, args) =>
        {
            this.ValidationMessages[args.ChangedProperty] =
                new ObservableCollection<IValidationMessage>(args.ValidationMessages);
        };
    }
    public Dictionary<string, ObservableCollection<IValidationMessage>> ValidationMessages
    {
        get
        {
            return this.validationMessages;
        }

        private set
        {
            this.validationMessages = value;
            this.OnPropertyChanged("ValidationMessages");
        }
    }

Now every-time validation changes, your view model will know and can update its observable collection of validation messages. Your view can bind to the view models collection and receive the updates immediately.

If you want to create a new dictionary containing an observable collection, you can use the extension method provided in the sample project to facilitate that. Rather than writing a for-each loop:

    var observableCollection = new Dictionary<string, ObservableCollection<IValidationMessage>>();
    foreach (var keyValuePair in this.AppUser.GetValidationMessages())
    {
        observableCollection.Add(
            keyValuePair.Key,
            new ObservableCollection<IValidationMessage>(keyValuePair.Value));
    }

    this.ValidationMessages = observableCollection;

You can condense this down to a single line.

    this.ValidationMessages = this.AppUser.GetValidationMessages().ConvertValidationMessagesToObservable();

The ideal method however is to handle the `ValidationChanged` event and swap out the value as shown above.
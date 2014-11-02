# Display validation messages on the UI (WPF)

Since each of the major platform stacks implement things differently, how you display the validation messages will vary between Windows Phone, WinRT, WPF and ASP.Net. Luckily, since the ValidatableBase and the rules associated to it are platform agnostic, you are basically free to handle rendering the validation messages however you want.

The sample code ships with a demonstration for universal windows apps, using XAML based UI. You can use the include value converters to convert the validation messages in to a format that can be consumed by the XAML designers.

### Multiple validation messages

If you have multiple validation messages to display, you can use the `IValidationMessageCollectionToStringCollectionConverter` class to convert the dictionary value in to a collection of strings that can be rendered out to the view.

    <Page.Resources>
        <converters:IMessageCollectionToStringCollectionConverter x:Key="CollectionConverter" />
    </Page.Resources>

            <ItemsControl ItemsSource="{Binding Path=ValidationMessages[Password], Converter={StaticResource CollectionConverter}}">
                <ItemsControl.ItemTemplate>
                    <DataTemplate>
                        <TextBlock Text="{Binding}"
                                   Foreground="Red" />
                    </DataTemplate>
                </ItemsControl.ItemTemplate>
            </ItemsControl>

### Single validation message

If your property only contains a single validation message, you can render it out using a TextBlock and the ValidationCollectionToSingleStringConverter class.

    <Page.Resources>
        <converters:ValidationCollectionToSingleStringConverter x:Key="ValidationCollectionToSingleStringConverter" />
    </Page.Resources>

            <TextBlock x:Name="EmailValidationErrorTextBlock"
                       Text="{Binding Path=ValidationMessages[Email], Converter={StaticResource ValidationCollectionToSingleStringConverter}}"
                       Foreground="Red" />

Of course this implementation can be replaced with something custom and more flexible if needed.
## Download and Import

In order to use the Fizz UI, first, add it within your project. This can be accomplished by manually downloading the unity package from the releases page or by cloning the repository and copy/paste FizzClient and FizzUI folder to your project.

## Initialize

Once you are done with importing you can use `FizzService` to Open/Close `FizzClient` instance. `FizzService` is set to DontDestroyOnLoad so it will be available throughout the game life cycle. 

First you need to replace APP_ID and APP_SECRET with yours in `FizzService`.

```csharp
private static readonly string APP_ID = "YOUR_APP_ID";
private static readonly string APP_SECRET = "YOUR_APP_SECRET";
```

Initialize the client by providing userId, userName, locale, services (analytics, chat or all) and is translation enabled. The initialization part should be places in Loading/Splash scenes where you have all the information that it need is available.

`FizzService` will Close the instance automatically if application quits but in case if you switch the user during game then you have to close it and open with new user.

```csharp
FizzService.Instance.Open(userId, userName, locale, services, translationEnabled, done => {
    if (done)
    {
        // Here
    }
});
```
### Channels
To add or remove channel from `FizzClient`, `FizzService` provide SubscribeChannel and UnsubscribeChannel functions. To subscribe to a channel you have to create a `FizzChannelMeta` model which will then be used to subscribe.

```csharp
FizzService.Instance.SubscribeChannel (new FizzChannelMeta () {
    Id = "CHANNEL_ID",
    Name = "CHANNEL_NAME",
    Group = "GROUP",
    FilterContent = true, //Filter Message Content for Profane Words
    PersistMessages = true, //Should save for history of not
    Readonly = false, // Used for UI to disable Input if set to true
    InitialQueryMessageCount = 50, // [Default and Max 50] Number of messages to fetch after Subscribe
    HistoryQueryMessageCount = 10, // [Default and Max 50] Number of messages to fetch in QuerryLatestMessages
});
```

For Unsubscribe

```csharp
FizzService.Instance.UnsubscribeChannel ("CHANNEL_ID");
```
To get the list of all channels

```csharp
List<FizzChannel> channels = FizzService.Instance.Channels;
```

or use this to get a specific `FizzChannel` by its Id

```csharp
FizzChannel channel = FizzService.Instance.GetChannel ("CHANNE_ID");
```


## UI

`FizzChatView` is the core component which can be added to any view (fullscreen/tab/popup) and can be configured to your requirements. Like you can enable/disable Channels View, Header Bar, Input and Translations.

The prefab to `FizzChatView` is located under FizzUI/Resource/FizzPrefabs/FizzChatView. 

After adding prefab to your desired screen you have to use its reference to configure it and add/remove channels from it.

### Configuration

```csharp
[SerializeField] FizzChatView ChatView;

// Somewhere in awake/start
ChatView.ShowHeaderView = true;
ChatView.ShowChannelsButton = true;
ChatView.ShowCloseButton = true;
ChatView.ShowInput = true;
ChatView.ShowMessageTranslation = true;

ChatView.EnableFetchHistory = true;
```

### Channels
You can add and remove channels from UI at anytime but all the channels should be subscribed before using `FizzService`. 

```csharp
ChatView.AddChannel ("CHANNEL_ID", /*Optional: Select*/ true);
ChatView.RemoveChannel ("CHANNEL_ID");

ChatView.SetCurrentChannel ("CHANNEL_ID");
```

For more detailed integration you can see our samples (FizzScreen, Tabs, Popup/Guild, Landscape) located under FizzUI/Samples. In sample `ConnectionScript` is common to initialize and subscribe channels. 
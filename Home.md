### FizzService
FizzService is an intermediate class(MonoBehaviour, DontDestroyOnLoad) designed to work as a bridge between FizzClient and FizzUI. It contains an instance of FizzClient which can be opened and closed according to game client need. It's also used to Subscribe and Unsubscribe channels when the client is opened.

### FizzChatView
FizzChatView is the core UI component which contains channel list, messages, and input. Channels are added and removed from it in order to show or hide them from view. But note that a channel should be Subscribed first by using FizzService. It can be configured to show/hide the channel list and input. It can be added to any container like Tabs and Popup etc. 

> Note: FizzChatView is designed with reference resolution of 750x1334.
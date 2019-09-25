## Real-Time Events

The Fizz platform includes a messaging service that supports sending real-time messages between internet-enabled machines (devices, services, etc). The Chat service uses the messaging system to push real-time events to the end users. These include events such as chat message published, chat message modified and chat message deleted.

## MQTT

The messaging system implements the MQTT protocol. MQTT is a lightweight publish-subscribe message transport. The pubsub model allows message publishers to communicate with message subscribers via topics. This allows the two to be decoupled from one another.

Please see http://mqtt.org/ for more details.

Being an open standard MQTT supports a wide variety of platforms. For a list of MQTT clients please see the https://github.com/mqtt/mqtt.github.io/wiki/libraries.

The Fizz MQTT broker can be accessed at mqtt.fizz.io (please note that TLS is supported).

## MQTT Standard Support

Currently, Chat does not support all the MQTT operations. All topic subscription and message publishing are done using the REST API. However, in the future more of the MQTT protocol will be supported.

## User Sessions

On connection, a session is created for a user. A user session stores all topic subscriptions and all unread messages. On session expiration, the topic subscriptions and unread messages are removed as well. When connecting with the messaging system the 'Session Present' flag is set to true if a session is being resumed or false if a new session is being created.

## At least Once Delivery

The messaging system supports the QoS1 quality level for ensuring least once delivery. However, this quality level is ensured as long as the user has an existing session on the system. This prevents message loss for a user that has intermittent access to the internet.

## State Synchronization

As mentioned, a user session in the messaging system stores both the topic subscriptions and the unread messages. If a new user session is started the application client must synchronize the state with the system. This includes the following:

* Subscribe (or resubscribe) to all channels the user is interested in.
* Fetch the last page of messages from the channel message journal.

Therefore when connecting with the system the client must check the value of the 'Session Present' flag and perform the following:

```csharp
void OnConnected(bool sessionPresent) 
{
    if (sessionPresent) 
    {
        return; // do nothing since all missed messages will be received
    }

    foreach (string channel in channelList) 
    {
        subscribeToChannel(channel); // subscribe to channel
        fetchMessages(channel); // store last page of messages in channel
    }
}
```

## Topic Messages

All message payloads published on the MQTT topics use a JSON payload with the following schema:

```csharp
{
  "id":   "string",   // Uniquely identifies the messages.
  "type": "string",   // Determines the type of the message.
  "from": "string",   // The id of the sender.
  "data": "string",   // The message payload.   
  "created": "string" // Time of message creation in Unix timestamp.
}
```

The following code snippet demonstrates a topic message declaration in C#.

```csharp
public class FizzTopicMessage
{
    public static readonly string KEY_ID = "id";
    public static readonly string KEY_TYPE = "type";
    public static readonly string KEY_FROM = "from";
    public static readonly string KEY_DATA = "data";
    public static readonly string KEY_CREATED = "created";

    public FizzTopicMessage(string json)
    {
        JSONNode data = JSONNode.Parse(json);
        Id = (long)data[KEY_ID].AsDouble;
        Type = data[KEY_TYPE];
        From = data[KEY_FROM];
        Data = data[KEY_DATA];
        Created = (long)data[KEY_CREATED].AsDouble;
    }

    public long Id { get; private set; }
    public String Type { get; private set; }
    public String From { get; private set; }
    public String Data { get; private set; }
    public long Created { get; private set; }
}
```

## Channel Messages

Each channel in the Chat service comprises of at least one topic (multiple topic can be created when load balancing the traffic on a channel). Operations performed on channels (e.g. publishing, editing or deleting a message) results in event published on the channel's topic. All events are encoded using topic messages (described above). The channel message payload is encoded as a JSON string and stored in the topic message's data property.

The following demonstrates parsing channel message events published on topic messages.

```csharp
  private void OnMessage(int connId, object sender, MqttApplicationMessageReceivedEventArgs args)
  {
      try
      {
          string payload = Encoding.UTF8.GetString(args.ApplicationMessage.Payload);
          FizzTopicMessage message = new FizzTopicMessage(payload);

          switch(message.Type) {
              case "CMSGP": // Channel Message Published
                  if (OnMessagePublished != null)
                  {
                      OnMessagePublished.Invoke(AdaptTo(message));
                  }
                  break;
              case "CMSGU": // Channel Message Updated
                  if (OnMessageUpdated != null)
                  {
                      OnMessageUpdated.Invoke(AdaptTo(message));
                  }
                  break;
              case "CMSGD": // Channel Message Deleted
                  if (OnMessageDeleted != null)
                  {
                      OnMessageDeleted.Invoke(AdaptTo(message));
                  }
                  break;
              default:
                  FizzLogger.W("unrecognized packet received: " + payload);
                  break;
          }
      }
      catch
      {
          FizzLogger.W("received invalid message: " + args.ApplicationMessage.Payload);
      }
  }

  private FizzChannelMessage AdaptTo(FizzTopicMessage message) 
  {
      JSONNode payload = JSONNode.Parse(message.Data);
      JSONClass translationData = payload["translations"].AsObject;
      IDictionary<string, string> translations = null;

      if (translationData != null)
      {
          translations = new Dictionary<string, string>();
          foreach (string key in translationData.Keys)
          {
              translations.Add(key, translationData[key]);
          }
      }

      return new FizzChannelMessage(
          message.Id,
          message.From,
          payload["nick"],
          payload["to"],
          payload["body"],
          payload["data"],
          translations,
          message.Created
      );
  }
}
```
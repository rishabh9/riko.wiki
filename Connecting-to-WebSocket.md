__Work-In-Progress__

You need to connect using web socket to receive various updates from Upstox. The internal web socket implementation 
(`MessageListener`) here uses the Java 9 Flow API to publish the incoming messages to the interested 
subscribers (`MessageSubscriber`). Example:

    public class TextMessageSubscriber implements MessageSubscriber {...}
    public class BinaryMessageSubscriber implements MessageSubscriber {...}
    public class ConnectionStatusSubscriber implements MessageSubscriber {...}
    
    ...

    List<MessageSubscriber> prepareAllTypesOfMessageSubscribers() {
        List<MessageSubscriber> subscribers = new ArrayList<>();
        subscribers.add(new TextMessageSubscriber());
        subscribers.add(new BinaryMessageSubscriber());
        subscribers.add(new ConnectionStatusSubscriber());
        return subscribers;
    }
    
    ...
    
    // Prepare the message subscribers
    List<MessageSubscriber> subscribers = prepareAllTypesOfMessageSubscribers();
    
    // Connecting to the web socket
    WebSocketService service = new WebSocketService(accessToken, apiCredentials);
    WrappedWebSocket socket = service.connect(subscribers);
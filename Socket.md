The socket components handles all web socket communication. It creates the server and sets up a pub/sub on redis.

The following methods are available on the socket component:

| Method | Parameters | Output |
| --- | --- | --- |
| `.toEveryone(..)` | \<string\> eventName, \<mixed\> payload | Send an event to all connected clients. |
| `.toChannel(..)` | \<string\> channelName, \<string\> eventName, \<mixed\> payload | Send an event to a specific channel/room. |
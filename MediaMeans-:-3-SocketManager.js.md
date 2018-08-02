This app only receives JSON string from the [Django](https://github.com/17chuchu/AutomaticBicycleInterface/wiki/Server-:-4-MeansManager). The WebSocket dependency is called [ReconnectingWebSocket](https://github.com/pladaria/reconnecting-websocket).

## SubScriber and Publisher
These dictionaries are a collection of subscribers and publishers room id.

```jsx
static subscriber = {}
static publisher = {}
```

## Handle New Room
`handlenewroom` is a function that will create a room using the id of the bike (A string bike id will be sent to `handlenewroom`).
```jsx
static handlenewroom = undefined
```


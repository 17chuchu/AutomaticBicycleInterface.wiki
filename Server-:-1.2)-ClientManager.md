## ClientManager.py
ClientManager is a child class of WebSocket. It is used to connect to client's react web-application that serves as an interface for a video stream and a controller for a bike. ClientManager.py is located in `server/ServerApplication/component/MeansManager.py`

### Initializing
Run a Thread that will keep this class running. This code is located at `server/ServerApplication/urls.py`.
```python3
ClientManager.py.initManager()  #line 18
```

### Port
ClientManager is a web socket server so it needs a port. You can customize its port number here.
```python3
meansport = 7001.  #line 20
```

### Client To String
This function will transform the Client model in models.py into a dictionary of string.
```python3
@staticmethod  #line 92
    def clienttoString(client):
        info = dict()
        info["id"] = client.id
        info["autoritytag"] = client.autoritytag
        info["username"] = client.username
        info["password"] = ""
        info["email"] = client.email
        return json.dumps(info)
```

## BicycleManager.py
BicycleManager is a child class of WebSocket. It is used to connect to Bicycle applications that will upload a video stream from a bike to a room id. Its location is server/ServerApplication/component/BicycleManager.py

### Initializing
Run a Thread that will keep this class running. This code is located at `server/ServerApplication/urls.py`
```python3
BicycleManager.initManager()  #line 19
```

### Port
MeansManager is a web socket server so it needs a port. You can customize its port number here.
```python3
meansport = 7010.  #line 32
```
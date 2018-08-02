This is python file will handle the communication between Django and ROS and the bike's camera.

## ClientSocket
The most important class would be `ClientSocket`. It connects the bike to the Django server.

### Bike ID
Bike ID is the id of this bike you can customise it here. The id can be as long as you want but it has to start with `BK-`. In addition, it must be unique (within the domain of bike id).
```python
bikeid = 'BK-1234'
```

### Port and IP
These are a port and an IP of the Django server.
```python
port = "7010"
ip = "localhost"
```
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

### Validate Token
This function will check if the token is valid or not. If this token has been created for 5 minute, it will be invalid. 
```python3
@staticmethod  #line 102
def validateToken(token):
    diff = datetime.datetime.now() - ClientManager.__tokenTimer[token]
    form = diff.total_seconds()
    return diff >= 300
```

### Refresh Token
This function will refresh a token. It will always be called when a user does some action. For example, request for a video stream or ask for control of a bike.
```python3
@staticmethod. #line 108
def refreshToken(token):
    ClientManager.__tokenTimer[token] = datetime.datetime.now()
```

### Login
This function will validate the username and password sent by a user.
```python3  #line 112
@staticmethod
def login(request):
    data = json.loads(request)

    # User can log in with either email or username
    if ("username" in data):  # Find a client with this username.
        userlist = Client.objects.filter(username=data["username"], password=data["password"])
    elif ("email" in data):   # Find a client with this email.
        userlist = Client.objects.filter(email=data["email"], password=data["password"])
    else:
        return ClientComment.generateLoginComment("Login Unsuccessful.")


    if (len(userlist) != 0):
        loginUser = userlist[0]
    else:
        return ClientComment.generateLoginComment("Login Unsuccessful.")

    if (loginUser.id in ClientManager.__loginUser):

        authToken = ClientManager.__loginUser[loginUser.id]
    else:
        authToken = str(uuid.uuid4()).replace("-", "")  # Generate new token.
        ClientManager.__loginUser[authToken] = loginUser.id  # Load the token into the dictionary.

    token = ClientComment.generateLoginComment(authToken)
    ClientManager.refreshToken(authToken)  # Refresh the loaded token.
    userlist[0].password = ""  # Empty the user's password before sending. (Security measure)
    token['info'] = ClientManager.clienttoString(userlist[0])  # Turn user's data into a dictionary of string.

    return token # Return the data.
```
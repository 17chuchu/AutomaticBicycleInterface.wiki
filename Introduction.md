# Welcome to the AutomaticBicycleInterface wiki!

Languages used
* Python3
* JavaScript (JSX)

AutomaticBicyckeInterface contains
* A Django server-side application that acts as a mailman. Every request from bikes and clients are sent through this application.
* 3 difference React web application. 
   - One for clients to control a bike and receive a video stream from that bike.
   - One for a bike to send a video stream and to receive inputs from a user.
   - One that will act as a media server to relay video stream from a bike to multiple users.
* A python application that turns inputs into ROS commands.
 

Components that are used to create this project.
* [Django](https://www.djangoproject.com)
* [React](https://reactjs.org)
* [WebRTC](https://github.com/andyet/SimpleWebRTC)
* [WebSocket](https://github.com/dpallot/simple-websocket-server)
* [ROS](http://www.ros.org)

# Diagrams
## Socket Connection
This is a diagram explain socket communication between each component.
![](https://drive.google.com/uc?export=download&id=1LVzBv1WcUYoxQAKDGLxeeaJmfWTlEPNK)

## WebRTC Connection
This is a diagram explaining WebRTC connection between each component. 

![](https://drive.google.com/uc?export=download&id=161i8srAzWzTPlGU5SEFqYWV34LmGcUDa)


# Sequence Diagrams
![](https://drive.google.com/uc?export=download&id=1Kg9j-zAfULpd0LmxfeSRjJwhPiw4E9IR)
![](https://drive.google.com/uc?export=download&id=1RCgn4oM3HCY01KYkBXitfUcO688e5NBh)
![](https://drive.google.com/uc?export=download&id=1YkXyTr4jv1RTCJM42nQ1JrGT452bf4ab)
![](https://drive.google.com/uc?export=download&id=1EauEQCQzbJhaqqk5aO-S4MCAIfNZKpCU)

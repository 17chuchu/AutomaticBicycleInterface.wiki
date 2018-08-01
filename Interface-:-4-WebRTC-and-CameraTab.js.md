This page will be [WebRTC](https://webrtc.org) and CameraTab.js. 

## WebRTC
WebRTC is a new way to efficiently create data streams by using peer to peer connection. This web-application use [SimeplWebRTC](https://github.com/andyet/SimpleWebRTC) version of WebRTC. 

WebRTC's part of this web-application is located in `src/component/CameraTab.js`. 

### Initialising 
This code block will initialize WebRTC on your web-application.
```js
componentDidMount() {
    this.webrtc = new SimpleWebRTC({
        url: 'http://141.44.17.141:8080'.  // Connect to this ip at this port
    });
    this.webrtc.on('videoAdded', this.addVideo);  // Add an event listener when a new video stream is added.
    this.webrtc.on('videoRemoved', this.removeVideo);  // Add an event listener when a existed video is removed.

    console.log("webrtc component mounted");
}
```

### Join Room
To join a room, execute this line. When you publish a video stream to a room, other clients in this room will know about it and can choose to receive or deny that video stream.
```js
this.webrtc.joinRoom(info.pack.token);
```
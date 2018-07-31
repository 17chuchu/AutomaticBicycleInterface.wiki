This instruction will explain how to install node, npm, and other necessary dependencies for this React-Web app on your Ubuntu machine.

## Installing
I advise you to use [WebStorm](https://www.jetbrains.com/webstorm/) or [Visual Studio Code](https://code.visualstudio.com) as your IDE. 

### Install node
Execute these command on your terminal to install [Node](https://nodejs.org/en/).

```
sudo apt-get update
sudo apt-get install nodejs
```

In addition, execute this other command to install npm.

```
sudo apt-get install npm
```

Lastly, execute this command to see if your Node is updated to the latest version or not. (The version that is used to develop this React app is 8.11.3)

```
nodejs -v
```
If the version you get is not the latest version. Then your Advanced Package Tool is not updated yet. Update it using `sudo apt-get update` and try again.
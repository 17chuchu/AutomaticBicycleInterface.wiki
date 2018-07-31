This file will manage socket connection with Django Server.

### Handle Action and Activity Code 

#### Handle Action
These are actions that will handle incoming package.
```js
static handlelogin = undefined
static handlecheckbike = undefined
static handleaskforvideo = undefined
static handleaskforcontrol = undefined
```

#### Acticity Code
These are codes that are used to identify packages and send them to the [Handle Action]() that will handle them.
```js
static activitycode = {
    default :   0,
    login   :   1,
    checkbike:  2,
    askforvideo:3,
    givedirection:4,
    askforcontrol:5,
    visitorlogin:6,
}
```
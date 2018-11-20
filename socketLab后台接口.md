## 前端初始化
> const socket = io.connect(socketServerURL);

----

## 前端触发事件

#### example:
> socket.emit(eventName, param);

----

#### eventName: login
#### param:
```
param: object
param.userId: string
param.userName: string
param.roomId: string
param.role: enumeration ('master' | 'slave')
```
----


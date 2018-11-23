## 前端初始化
```
const socket = io.connect(socketServerURL);
```
----
----
## 前端触发事件
#### example:
```
socket.emit(eventName, param);
```
----
#### eventName: 'login'
#### param: user
----
#### eventName: 'operation'
#### param:
```
param: object
param.actionType: string
param.actionPayload: Array< object > // 先直接这样复用redux action来做, 不行再想办法
```
----
#### eventName: 'broadcast'
#### param: any
----
----
## 前端监听事件
#### example: 
```
socket.on(eventName, param => callback(param))
```
----
#### eventName: 'operation' // 该房间内有master用户发送operation
#### param:
```
param: object
param.actionType: string
param.actionPayload: object
```
----
#### eventName: 'login' // 有其他用户登入该房间
#### param:
```
param: object
param.onlineUser: Array[ <user> ]
param.user: Array[ <user> ]
```
----
#### eventName: 'logout' // 有其他用户登出该房间
#### param:
```
param: object
param.onlineUser: Array[ <user> ]
param.user: Array[ <user> ]
```
----
#### eventName: 'reLogin' // 需要重新login, 在第一次连接后会触发该事件
#### param: null
----
#### eventName: 'broadcast'
#### param: any
----
----
## 数据格式
#### user:
```
param: object
param.userId: string
param.userName: string
param.roomId: string
param.role: enumeration ('master' | 'slave')
```

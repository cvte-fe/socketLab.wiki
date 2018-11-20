## common
通用接口。

### connect
连接 socket，进入直播模式，第一个进入的为 master（后台 socket 设置）。

parameter:
`url: string`

return:
`connectPromise: Promise`

#### example
```javascript
const core = new EnowCore();
core.connect(socketUrl).then(() => {
  // broadcast or listen something
});
```

## master
master 接口。

### broadcast
广播行为数据

parameter:
`action: string`
`data: object`

#### example

```javascript
const core = new EnowCore();
core.broadcast('draw', {
  x: 100, y: 100
});
```

## slave
slave 接口。

### on
接收行为数据

parameter:
`action: string`
`callback(data): function`：这里给出的 data 是累计了历史数据的 data

#### example

```javascript
const core = new EnowCore();
core.on('draw', data => {
  // use data to draw something
});
```

## main action name and corresponding data format

| action name | data format |  |
| ----------- | ------ | ------ |
| drag | {x: number, y: number} | 拖拽 |
| turnSlide | {slideId: string} | 切页 |
| nextAnimation | null | 下一动画 |
| prevAnimation | null | 上一动画 |
| draw | {x: number, y: number} | 绘制 |
| erase | {x: number, y: number} | 擦除 |

擦除和绘制直播实现稍难，可以暂不考虑。
其他的 action 可以和 redux 中的 action 保持一致，直接使用 redux 传递。
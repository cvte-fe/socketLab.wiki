## master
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
## Configuration

| Name        | Type           | Description  |
| ------------- |:-------------| :-----|
| prefix      | string | Storage key name prefix for jobs. Default: `sq_jobs`
| timeout      | integer      |   Worker delay time of between two taks. Default: `1000` |
| limit | integer      | Runnable task limit. Default: `-1 (limitless)` |
|network | boolean      | Run the queue when the network is reachable. Default: `false` |
|debug| boolean      | Debug mode Default: `false` |

**Example:**

```javascript
const queue = new Queue({
  prefix: 'my-Queue', 
  timeout: 1500, 
  limit: 50, 
  principle: Queue.FIFO
})
```

Other ways config the queue (runtime):

```javascript
const queue = new Queue;
queue.setTimeout(15000);
queue.setLimit(50);
queue.setPrefix('my-Queue');
queue.setPrinciple(Queue.LIFO);
queue.setNetwork(true);
queue.setDebug(true);
```
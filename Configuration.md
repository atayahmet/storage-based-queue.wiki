## Configuration

| Name    | Type    | Description                                            |
| ------- | :------ | :----------------------------------------------------- |
| prefix  | string  | Storage key name prefix for jobs. Default: `sq_jobs`   |
| timeout | integer | Worker delay time of between two taks. Default: `1000` |
| limit   | integer | Runnable task limit. Default: `-1 (limitless)`         |
| debug   | boolean | Debug mode Default: `true`                            |
| storage | string  | Task store type. Default: `inmemory`                            |

**Example:**

```javascript
const queue = new Queue({
  storage: "localstorage",
  prefix: "my-prefix",
  timeout: 1500,
  limit: 50,
  principle: Queue.FIFO,
});
```

Other ways config the queue (runtime):

```javascript
const queue = new Queue();
queue.setTimeout(15000);
queue.setLimit(50);
queue.setPrefix("my-prefix");
queue.setPrinciple(Queue.LIFO);
queue.setStorage("localstorage");
queue.setDebug(true);
```

## Storage Options

* localstorage
* indexeddb
* websql
* inmemory

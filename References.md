All methods will explain in this section with examples.


### add()

Create new task and return it's queue id.

| Name     | Type    | Description                                        |
| -------- | :------ | :------------------------------------------------- |
| handler  | string  | Worker class name.                                 |
| args     | string  | Worker parameters.                                 |
| priority | string  | Queue priority value. Default: `0`                 |
| tag      | string  | Task idenitity tag.                                |
| unique   | boolean | Only single task in storage by tagging until done. |

**Parameter:** `Object`

**Return:** `Promise<boolean | string>`

**Example:**

```javascript
const queue = new Queue();
const channel = queue.create("channel-name");

channel.add({
  handler: "SendEmail",
  tag: "email-sender",
  args: { email: "johndoe@example.com", fullname: "John Doe" },
  priority: 2,
}).then(result => {})
```

### start()

Start the queue listener. If has any tasks waiting the run, starts the process of these tasks.
Next when adding tasks will run automaticly.

**Parameter:** `None`

**Return:** `Promise<Boolean>`

**Example:**

```javascript
const queue = new Queue();
const channel = queue.create("channel-name");

channel.start().then(status => console.log(status));
```

### stop()

Stop the queue listener after current tasks is done.

**Parameter:** `None`

**Return:** `Void`

```javascript
channel.stop();
```

### forceStop()

Stop the queue listener including current task.

**Parameter:** `None`

**Return:** `Void`

```javascript
channel.forceStop();
```

### create()

Create a new channel.

**Parameter:** `String`

**Return:** `Channel class instance`

```javascript
const channel = qeueu.create("channel-a");

channel.add({
  handler: "SendEmail",
  args: { email: "johndoe@example.com", fullname: "John Doe" },
}).then(result => {})
```

### isEmpty()

Checks the channel repository has any task.

**Parameter:** `None`

**Return:** `Promise<Boolean>`

```javascript
channel.isEmpty().then(status => console.log(status));
```

### count()

Get the number of tasks.

**Parameter:** `None`

**Return:** `Promise<Number>`

```javascript
channel.count().then(count => console.log(count));
```

### countByTag()

Get the number of tasks by a specific tag.

**Parameter:** `None`

**Return:** `Promise<Number>`

```javascript
channel.countByTag("send-email").then(count => console.log(count));
```

### clear()

Clear all tasks.

**Parameter:** `None`

**Return:** `Promise<Void>`

```javascript
channel.clear().then(() => );
```

### clearByTag()

Clear all tasks by a specific tag.

**Parameter:** `String`

**Return:** `Promise<Void>`

```javascript
channel.clearByTag("send-email").then(() => )
```

### has()

Checks a task by queue id.

**Parameter:** `String`

**Return:** `Promise<Boolean>`

```javascript
channel
  .add({
    handler: "SendEmail",
    args: { email: "johndoe@example.com", fullname: "John Doe" },
  })
  .then(id => {
    channel.has(id).then(result => console.log(result));
  });
```

### hasByTag()

Checks a task by tag.

**Parameter:** `String`

**Return:** `Promise<Boolean>`

```javascript
channel.hasByTag("email-sender").then(result => console.log(result));
```

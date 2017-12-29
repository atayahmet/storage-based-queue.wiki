All methods will explain in this section with examples.


### add()

Create new task and return it's queue id.

| Name        | Type           | Description  |
| ------------- |:-------------| :-----|
| handler      | string | Worker class name.
| args      | string | Worker  parameters.
| priority      | string | Queue priority value. Default: `0`
| tag      | string | Task idenitity tag.
| unique | boolean | Only single task in storage by tagging until done.


**Example:**


```javascript

queue.add({
  handler: 'SendEmail',
  tag: 'email-sender',
  args: {email: 'johndoe@example.com', fullname: 'John Doe'},
  priority: 2
});

```

### start()

Start the queue listener. If has any tasks waiting the run, starts the process of these tasks.
Next when adding tasks will run automaticly.

**Example:**

```javascript
const queue = new Queue;

queue.start();
```

### stop()

Stop the queue listener after current tasks is done.

```javascript
queue.stop();
```

### forceStop()

Stop the queue listener including current task.

```javascript
queue.forceStop();
```

### create()

Create a new channel.

```javascript
const channelA = qeueu.create('channel-a');

channelA.add({
  handler: 'SendEmail',
  args: {email: 'johndoe@example.com', fullname: 'John Doe'}
});

channelA.start();
```

### isEmpty()

Checks the channel repository has any task.

```javascript
channel.isEmpty()
```

### count()

Get the number of tasks.

```javascript
channel.count();
```

### countByTag()

Get the number of tasks by a specific tag.

```javascript
channel.countByTag('send-email');
```


### clear()

Clear all tasks.

```javascript
channel.clear();
```

### clearByTag()

Clear all tasks by a specific tag.

```javascript
channel.clearByTag('send-email');
```

### has()

Checks a task by queue id.

```javascript
const id = channel.add({
  handler: 'SendEmail',
  args: {email: 'johndoe@example.com', fullname: 'John Doe'}
});
```

```javascript
channel.has(id);
```

### hasByTag()

Checks a task by tag.

```javascript
channel.hasByTag('email-sender');
```
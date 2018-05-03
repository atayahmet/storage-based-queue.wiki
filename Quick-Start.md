### Installation

```sh
$ npm install storage-based-queue --save
```

**import:**

```javascript
import Queue from "storage-based-queue";
```

**import via script tag:**

```html
<script type="text/javascript" src="node_modules/storage-based-queue/dist/queue.js">
```

**Create instance:**

```javascript
new Queue();
```

**Worker class:**

```javascript
class SendEmail {
  retry = 2;

  handle(args) {
    try {
      return new Promise((resolve, reject) => {
        resolve(true);
      });
    } catch (e) {
      reject("rejected");
    }
  }
}
```

> **Note:** The return value of the worker classes must be promise.

**Worker Register:**

```javascript
Queue.workers({ SendEmail });
```

**Create channel and run queue listener:**

```javascript
const queue = new Queue();

const channelA = queue.create("send-email");

channelA.start().then(result => {})
```

Add a job to **channelA** listener:

```javascript
channelA.add({
  handler: "SendEmail",
  args: { email: "johndoe@example.com", fullname: "John Doe" },
}).then(result => {})
```

That's it!

The queue will start automatically because we have already started the **start()** method

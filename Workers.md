## Advanced Workers

Below the detailed worker class usage.

```javascript
class SendEmail {
  retry = 2;
  timeout = 1200;

  handle(args, user, order) {
    return new Promise((resolve, reject) => {
      if (something) {
        resolve(true);
      } else {
        reject('rejected')
      }
    });
  }
  
  before(args) {
    // do something in same context
  }
  
  after(args) {
    // do something in same context
  }
}
```

> **Note:** The worker classes has two events. **before** and **after**

**Register:**
```javascript
const user = new User;
const order = new Order;

Queue.register([
  { handler: SendEmail, deps: { user, order } }
]);

```
## Drivers

Supported driver/plugin system for custom environments.

> **Note:** Just supported storage driver for now.

### Create custom storage driver.

First, you need to create class which having to below methods. Then implement it to your environment logic.

| Name  | Parameter(s)                    | Description                    | Return              |
| ----- | :------------------------------ | :----------------------------- | :------------------ |
| get   | name `(string)`                 | Take item from storage by key. | Promise &lt;Array>  |
| set   | key `(string)`, value `(Array)` | Add item to storage.           | Promise&lt;any>     |
| has   | key `(string)`                  | Item checker in storage.       | Promise&lt;boolean> |
| clear | key `(string)`                  | Remove an item from storage    | Promise&lt;any>     |

Add your custom storage driver to use.

```javascript
Queue.use({ storage: MyStorageAdapter });

const queue = new Queue();
```

> **Note:** You must add the driver before the class instantiate.

That's it.

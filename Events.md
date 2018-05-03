```javascript
queue
  .add({
    handler: "SendEmail",
    tag: "email-sender",
    args: { email: "johndoe@example.com", fullname: "John Doe" },
    priority: 2,
  })
  .then(result => {
    // do something
  });

// Example before vent
queue.on("email-sender:before", function() {
  // do something
});
```

```javascript
queue.on("[tag]:before", function() {
  // ...
});
```

```javascript
queue.on("[tag]:after", function() {
  // ...
});
```

Tab specific wildcard events.

```javascript
queue.on("[tag]:*", function() {
  // ...
});
```

Wildcard events.

```javascript
queue.on("*", function() {
  // ...
});
```

All error events.

```javascript
queue.on("error", function() {
  // ...
});
```

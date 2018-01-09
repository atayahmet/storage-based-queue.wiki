```javascript
queue.on('[tag]:before', function() {
   console.log('test-3 beforeeee');
});
```

```javascript
queue.on('[tag]:after', function() {
  console.log('test-3 afterrr');
});
```

```javascript
queue.on('[tag]:*', function () {
  console.log('test beforeeee');
});
```

```javascript
queue.on('*', function () {
  console.log('wild card');
});
```

```javascript
queue.on('error', function () {
  console.log('error event');
});
```
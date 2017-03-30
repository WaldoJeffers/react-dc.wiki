## General concepts
**React-dc** is designed to be as easy as possible to use if you already know to use [dc](http://dc-js.github.io/dc.js/docs/html/). If dc has a `someChart` class, with a `someAttribute()` method used as follows:
```js
dc.someChart('#some-container').someAttribute(50);
```
then, the equivalent React component in React-dc is `<SomeChart />`, accepting a `someAttribute` attribute expecting a value of the same type as dc's method:
```jsx
<SomeChart someAttribute={50} />
```

So far so good.
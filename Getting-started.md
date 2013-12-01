Using component in your app is easy. 

* Add a `component.json` for your application. It's like a `package.json`:

```json
{
  "name": "example_app",
  "main": "app.js",
  "scripts": [
    "app.js"
  ],
  "styles": [
    "app.css"
  ]
  "dependencies": {
    "components/backbone": "~1.0"
  }
} 
```

Inside `app.js`:

```javascript
  Backbone = require('Backbone')
  // app code
```

Component recommends using `Make` for building your application.
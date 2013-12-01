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

Component recommends using `Make` for building your application.
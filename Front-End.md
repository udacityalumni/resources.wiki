## Front End Resources

### React

### Redux

### ECMAScript (ES6-7):
We recommend that our projects adopt stable features of the [ECMAScript specification](http://www.ecmascript.org/) as they are released to the public.  We will use Babel until all of the desired features are included in the majority of web browsers. 

An example of the [Babel presets](https://github.com/RyanCCollins/react-redux-simple-starter/blob/master/package.json) we have used is as follows
```
  "babel": {
    "presets": [
      "es2015",
      "react",
      "stage-0"
    ]
  }
```

If you need to, please take a look at the following resources regarding ES6.
* [ES6 Features](http://es6-features.org/)
* [ES6 in 350 Bullet Points](https://ponyfoo.com/articles/es6)
* [ES6 And Beyond](https://github.com/getify/You-Dont-Know-JS/tree/master/es6%20%26%20beyond) from the YDKJS Series by Kyle Simpson.
* [ES6 for Everyone](https://es6.io/) Although a paid course, the ES6 for everyone series is very in depth.

### Boilerplate

### Tooling

### Generator

### Testing

### Best Practices
We use the [ESLint AirBnb Configuration](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb) as a starting point for our project's style guide and best practices.  With the proper tooling setup, there is absolutely no need to memorize all of the rules.  Instead, you can use the power of static analysis to alert you via the [command line](http://eslint.org/docs/user-guide/command-line-interface) and the [editor integrations](http://eslint.org/docs/user-guide/integrations) when you have violated an error.

### Style Guide
We follow the AirBnb [JavaScript](https://github.com/airbnb/javascript) and [React / JSX](https://github.com/airbnb/javascript/tree/master/react) Style Guides.  We strongly encourage that every Front End Contributor reads these guides and also encourage an open dialog.  

The built in tooling with ESLint and the Git pre-commit hooks will enforce these best practices and style guides. If any of the rules enforced by the style guide is not clear, please consult one of your team leaders.
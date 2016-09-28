## Front End Resources
![Udacity Alumni Loves React](https://github.com/RyanCCollins/cdn/blob/master/alumni-webapp/udacity-heart-react.png?raw=true)

## Project Management
We will be using the Github issue trackers through Waffle.io, which serves as a UI to track tickets.
- [Waffle Front End](https://waffle.io/udacityalumni/alumni-client)

### React
React JS provides a declarative API for building dynamic html views. We intend to utilize React to its full potential as the main View library of our stack.

As part of the platform team, [Andreas Daiminger](https://github.com/adai183) and [Ryan Collins](https://github.com/RyanCCollins) are providing much of the tooling and boilerplate required to get started with using React best practices.  This includes: a starter project, a build process, style guides and even scaffolding / code generation. More information on these tools will be provided in this wiki.

React includes fantastic [Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en), the usage of which is highly encouraged.

#### Resources / Documentation
* [Official Documentation](https://facebook.github.io/react/)
* [ReactJS Fundamentals](http://courses.reactjsprogram.com/courses/reactjsfundamentals) A superb course that goes over the basics of React.  Please be aware, however, that this course uses ES5 and we are intending to use ES2015 / ES6.
* [SurviveJS](https://survivejs.com/) Learn React, Webpack and the ecosystem

More resources
* [React for Beginners](https://reactforbeginners.com/) Wes Bos is Boss
* [Learn Redux](https://learnredux.com/)
* [Advanced React, Redux and ES6](https://app.pluralsight.com/library/courses/react-redux-react-router-es6/table-of-contents)
* [Egghead Redux](https://egghead.io/courses/getting-started-with-redux)

### Redux
Redux provides a simple API to incorporate a stateless unidirectional data flow architecture.

Redux includes fantastic [Developer Tools](https://github.com/gaearon/redux-devtools), which can be used to monitor your application state and even [travel through time](https://onsen.io/blog/react-redux-devtools-with-time-travel/)!  There are plenty of use-cases for the developer tools and their usage is highly encouraged.

#### Resources / Documentation
* [Official Documentation](http://redux.js.org/)
* [Getting started with Redux - Egghead Series](https://egghead.io/courses/getting-started-with-redux)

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
The Front End platforms team has setup an awesome boilerplate for this project.  Documentation for the boilerplate is [available here](https://github.com/RyanCCollins/scalable-react-boilerplate).  Please see the [generators section](https://github.com/udacityalumni/resources/wiki/Front-End#generators) below and in the boilerplate's documentation page for details about code generation and scaffolding.

### Tooling
We are using Webpack, babel and a whole fleet of Front End tools that make the development process a breeze.  All of the tooling is included with the repository.  As mentioned elsewhere, to get the most out of the tools, you should make sure that you install the [ESLint Plugin](https://github.com/AtomLinter/linter-eslint) for your text editor and also install the [React Devtools](https://github.com/facebook/react-devtools) and also the [Redux Devtools](https://github.com/gaearon/redux-devtools) packages in your web browser.

### Generators
Thanks to [Andreas Daiminger](https://github.com/adai), we have some brilliant React / Redux code generation tools.  Please see [the generator documentation](https://github.com/RyanCCollins/scalable-react-boilerplate#generators).  If you find that you don't use the generators, please ensure that you follow the file structure for components so that our project remains modular and follows the best practices set forward by the platforms team.

If you need a reference for the file structure, please refer to the original boilerplate project: [Components](https://github.com/RyanCCollins/scalable-react-boilerplate/tree/master/app/src/components/FeatureFirstComponent) and [Containers](https://github.com/RyanCCollins/scalable-react-boilerplate/tree/master/app/src/containers/FeatureFirstContainer).

### Testing
We are encouraging TDD with this project and will be using a multitude of testing tools to enable full test coverage for our apps.  Our [boilerplate / starter project](https://github.com/RyanCCollins/scalable-react-boilerplate) has all of this enabled and configured by default, but a solid understanding of the technology is encouraged

#### Testing Stack / Libraries used
* [Expect](https://github.com/mjackson/expect) Assertion Library that lets you write better assertions
* [Enzyme](https://github.com/airbnb/enzyme) Enzyme is a JavaScript Testing utility for React that makes it easier to assert, manipulate, and traverse your React Components' output.
* [Karma](https://karma-runner.github.io/1.0/index.html) Test runner - The main goal for Karma is to bring a productive testing environment to developers. 
* [Mocha](https://mochajs.org/) is a feature-rich JavaScript test framework running on Node and in Browser

#### Testing Pipeline
Individual developers will be expected to only submit code when it has past all tests.  On top of that, developers will work with their team to come up with a strategy for writing tests before implementing features throughout the development of the project.  Please talk with your team leader if you are unclear on how you should approach testing.

We will be adding pre-commit hooks to ensure that all tests pass and that all code is sufficiently linted prior to submission to the master branches in the repositories.

TDD Resources
* [Learn TDD](https://github.com/dwyl/learn-tdd)
* [Functional Unit Testing](https://www.sitepoint.com/javascript-testing-unit-functional-integration/)

### Best Practices
We use the [ESLint AirBnb Configuration](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb) as a starting point for our project's style guide and best practices.  With the proper tooling setup, there is absolutely no need to memorize all of the rules.  Instead, you can use the power of static analysis to alert you via the [command line](http://eslint.org/docs/user-guide/command-line-interface) and the [editor integrations](http://eslint.org/docs/user-guide/integrations) when you have violated the style guide / best practices.

### Style Guide
We follow the AirBnb [JavaScript](https://github.com/airbnb/javascript) and [React / JSX](https://github.com/airbnb/javascript/tree/master/react) Style Guides.  We strongly encourage that every Front End Contributor reads these guides and also encourage an open dialog regarding style amongst the entire community.  

The built in tooling with ESLint and the Git pre-commit hooks will enforce these best practices and style guides. If any of the rules enforced by the style guide are confusing or unclear, please consult with one of your team leaders.
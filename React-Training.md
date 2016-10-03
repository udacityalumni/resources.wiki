## React Demonstration / Training
On October 3, 2016, we are holding a live demonstration of coding with React.

Here is a [link to the Demo](https://www.youtube.com/watch?v=fr2Atq-y1Eg).

During the demo, Ryan Collins and Andreas Daimainger will be talking about React and all of the details of the setup of our projects.  Ryan will be live coding one of the Udacity Alumni Web App's components to demonstrate how powerful and easy React and the tooling is.

### Topics

### Terminology

### React

#### JSX
JSX is a fantastic syntax that makes writing React very fun and easy.  Just like with HTML, JSX lets you describe the structure of your UI as a Tree or Graph of connected nodes.
Each JSX component must have only one parent DOM Node.

![React DOM Tree](https://github.com/RyanCCollins/cdn/blob/master/misc/component-dom-tree.png?raw=true)

```
// Good
const Component = () => (
  <div>
    <h1>Hello World</h1>
  </div>
);
// Bad
const Component = () => (
  <div><h1>Hello World</h1></div>
  <span>Oops, no parent node</span>
);
```

It gets compiled into regular JavaScript objects.  For example

```
// JSX
const App = () => (
  <Form>
    <Form.Row>
      <Form.Label />
      <Form.Input />
    </Form.Row>
  </Form>
);
// Gets compiled into:
const App = (
  React.createElement(Form, null,
    React.createElement(Form.Row, null,
      React.createElement(Form.Label, null),
      React.createElement(Form.Input, null)
    )
  )
);
```

More Resources on JSX
- [JSX in depth](https://facebook.github.io/react/docs/jsx-in-depth.html)

#### Containers (Higher order components)
- State: Containers sit on top of other components and take care of managing state for their children components.
- Component Lifecycle
  - [React Docs on Component Lifecycle](https://facebook.github.io/react/docs/jsx-in-depth.html)

![React Container Life Cycle](https://camo.githubusercontent.com/461765618c95d7d3d0941d767a95855cb5698195/687474703a2f2f7279616e73756b616c652e636f6d2f76697a2f74682f6a732f72656163746a735f636f6d706f6e656e745f6c6966656379636c652f696e697469616c5f72656e6465722e706e67)

- Components
  - Stateless Functional Components: Take props and render UI.  Uses JSX and the virtual dom to make building UI very declarative.  Pure functions[Pure Functions](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-pure-function-d1c076bec976).
- Pages / Routes

Redux
- Action Creators
- Reducer functions
- State Management

Webpack
- Loaders
- Babel
- ES6 - Never write the word var or function again.

### Demonstration
For the demonstration, we will be creating a part of the actual alumni application. The part that we are going to be working on is the Single Post view, for viewing the content of one of the articles posted on the site.

The goal of the demonstration is to show how you go about creating UI with React and the tooling.  We will also be discussing the basics of React and the React ecosystem as a whole.

Below is 
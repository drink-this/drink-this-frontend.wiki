# ReactJS

## What is ReactJS?

React is a free and open-source front-end JavaScript library for building user interfaces or UI components. It is maintained by Facebook and a community of individual developers and companies. React can be used as a base in the development of single-page or mobile applications.

***
### It is Declarative

React makes it painless to create interactive UIs. Design simple views for each state in your application, and React will efficiently update and render just the right components when your data changes.
***
### It is Component-Based

Build encapsulated components that manage their own state, then compose them to make complex UIs.
Since component logic is written in JavaScript instead of templates, you can easily pass rich data through your app and keep state out of the DOM.
***
### It offers State
In addition to taking input data (accessed via this.props), a component can maintain internal state data (accessed via this.state). When a component’s state data changes, the rendered markup will be updated by re-invoking render().

***

# FLUX

## What is FLUX?

Flux is the application architecture that Facebook uses for building client-side web applications. It complements React's composable view components by utilizing a unidirectional data flow. It's more of a pattern rather than a formal framework.
***
Flux comes with three main parts. Stores, actions, and components. 

### Stores
Mostly a stateless singleton object that manages when a component or components need to be re-rendered or have their state altered by completing an Action and "emitting" an update to specific components.

An example could be a `AuthStore` which communicates to components dealing with logging in, logging out, and registering.

Stores are placed inside of `src/stores/`

***
### Components
Components have state and properties with `this.state` and `this.props`. `this.state` is mutated or updated using `this.setState({})` using this function `setState` tells react a change occurred and it must re-render the component and it's child components, if any are used in it's render function. `this.props` are only changed during a re-render and never mutated like state is.

Components are placed inside of `src/components/` subdirectories can be created to contain a domain and some organization. Example `src/components/auth/`

```js
import React from 'react';

export default class Title extends React.Component {
  constructor(props) {
    super(props);
  }

  render() {
    return (
      <h1>{this.props.text}</h1>
    )
  }
}

// Usage
<Title text='Welcome' />
```

[More on the Component Life-cycle](https://reactjs.org/docs/react-component.html)
***
### Actions
Actions are things the components create. When a user clicks a `log in` button then an action is dispatched via an event handler called the `AppDispatcher` which finds the given registered action and performs that action. For instance for the `log in` button, it will send an action called `LOG_IN` passing a `payload` with data containing the user's login information. Since this is a server request the action is in it's own file where the action takes place. When the action is complete an explicit call `Actions.finish(payload)` is called so that the specified store(s) can emit a change on the given components.

Actions are placed inside `src/actions/`. More organization can be created, for example, `src/actions/auth_actions/`

```js
// File: src/actions/example_store_actions/
// Actions is the Singleton that handles and stores Actions.
import Actions from '../../core/app_actions.js';

// Axios makes the Http Requests from the browser to the backend
import Axios from 'axios';

// The Store we wish to use when we are ready to finish the action and pass data to components
import ExampleStore from '../../stores/example_store.js';

// Router is the Helper class which prepares the HTTP request for Axios and offers basic HTTP response handling
import Router, { checkStatus, handleError } from '../../core/router.js';

// Use a constant to define a global ID for the name of this Action
import { GET_EXAMPLE_MESSAGE } from '../../constants.js';

Actions.register(GET_EXAMPLE_MESSAGE, payload => {
  Axios(Router.request('GET', GET_EXAMPLE_MESSAGE, {
    path_args: {id: payload.id}
  }))
  .then(checkStatus)
  .then(response => {
    ExampleStore.setExampleMessage(response.data.message);
    Actions.finish(payload);
  }).catch(handleError);
});
```
The main pieces here are `Actions.register`, `Axios`, `Router.request`, `.then`, and `Actions.finish(payload)`.
`Actions.register` will register this action to the Actions singleton where is can be later looked up. This happens only once but the lambda function `payload => { ... } ` is called multiple times when `GET_EXAMPLE_MESSAGE` action is dispatched.

`payload` contains all the information about this action. The main pieces are any data you wish to send over from the component is the name of the `action`, any `data` to be send over, and `emitOn`.

#### Example of a payload
```js
{
  action: 'name-of-action',
  data: { id: 4 },
  other: 'js',
  emitOn: [{
    store: ExampleStore,
    componentIds: [ID_NAME_1, ID_NAME_2]
  }, {
    store: AnotherStore,
    componentIds: [ID_NAME_3, ID_NAME_4]
  }]
}
```
This lets us access the payload like this: `payload.data.id`, `payload.action`, `payload.other`

#### Example of a payload being sent via `AppDispatcher`
```js
AppDispatcher.dispatch(payload)
// OR
AppDispatcher.dispatch({
  action: 'name-of-action',
  data: { id: 4 },
  other: 'js',
  emitOn: [{
    store: ExampleStore,
    componentIds: [ID_NAME_1, ID_NAME_2]
  }, {
    store: AnotherStore,
    componentIds: [ID_NAME_3, ID_NAME_4]
  }]
})
```
### Including the action for the entire application
The last wire up for the application so that the core can include an action you need to "register" it in the `src/actions/action_repo.js` file with an import
```js
import './example_store_actions/get_example_message.js';
import './auth_store_actioins/login.js'; // another example
```
When the application is booted up this file is executed and the actions are then registered to the app.
***
# Router (not to be confused with the React-Router)
Router in the application core is just a way to prepare the request that Axios uses to send an http request. 

To setup an enpoint for the backend or an API endpoint, navigate to `src/config/routes.js`

```js
import * as Constants from '../constants.js';
import Router from '../core/router.js';

/**
 * Register the rest of your routes below. The following can be deleted or
 * used for future reference.
 */

Router.registerRoute(Constants.GET_EXAMPLE_MESSAGE, args => {
  return `/getExampleMessage/${args.id}`;
});
```
Then when the following is performed
```js
Router.request('GET', GET_EXAMPLE_MESSAGE, {
  path_args: { id: payload.id },
  params: {
    name: 'something'
  }
})
```
This will return
```js
{
  method: 'GET',
  url: '/getExampleMessage/5', // given my path_args via Router.partialPath
  headers: /* prepared by Router */,
  data: { // Data is the body of the request
    name: 'something' 
  }
}
```
The Action matches the the endpoint and maps based on the constant `GET_EXAMPLE_MESSAGE`.
***
# React-Router

[Link to quick start docs](https://reactrouter.com/web/guides/quick-start)

its an NPM package that lets the React framework display different components based on the path of the url.

Using JSX syntax we wrap everything in the `<Router>` tags. Inside of that we the `<Switch>` tag. This tag will look at all of its child routes and render only the first match that it finds. Be sure to put the routes in the correct order as not to overshadow other routes. The last tag is the `<Route>` tag. This tag is used to specify the path to match and what component to render. The path is a string. The component is inside of {} so that React can know which component to use since the component is either a function or a class.

![react-router-screenshot](react-router-screenshot.png)

![react-imports](react-import.png)

The screenshot above shows what were using to pull this all together. We import BrowserRouter and rename it as Router, Switch, and Route from the react-router-dom package. The last four lines are the components we created. Doing this tells React where to find these components and we can use them in this file. Below shows it all together.

![alltogether](alltogether.png)

# Additional Resources to Read
[What is `export default`?](https://developer.mozilla.org/en-US/docs/web/javascript/reference/statements/export)

[React Router Redirects](https://reactrouter.com/web/api/Redirect)
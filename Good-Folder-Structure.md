Using create-react-app should create an application for you with a relatively robust webpack configuration that can handle both development using file watchers and production by bundling your app into a distributable directory.  From there, you will see that the entire application lives under the src directory.  Unfortunately, it does not offer you much directory structure to follow.  The following structure is suggested:


```
src
|---components
|   |---MyComponent
|   |   |---**index.js​** ​​-- This is for making sure that when you reference src/components/MyComponent, it routes correctly to MyComponent.js
|   |   |---**MyComponent.js** -- This is where the actual component lives
|   |   |---**MyComponent.css** -- This is where component-specific styles live
|   |   |---**MyComponent.test.js** -- This is where the tests for this component live
|   |
​|   |---...
|
|---containers
|   |---MyContainer
|   |   |---**index.js** ​​-- This is for making sure that when you reference src/components/MyContainer, it routes correctly to MyContainer.js​
|   |   |---**MyContainer.js** -- This is where the actual container lives
|   |   |---**MyContainer.css** -- This is where the container-specific styles live
|   |   |---**MyContainer.test.js** -- This is where the tests for the component live
|   |
|   |---...
|
|---redux​
|   |---actions
|   |   |---**setMyState.js** -- This is an action creator for altering your redux state
|   |   |---**setMyState.test.js**
|   |   |---...
|   |
|   |---queries
|   |   |---**myStateQueries.js** -- This is a reusable set of queries to help traverse the redux state
|   |   |---**myStateQueries.test.js**
|   |   |---...
|   |
|   |---reducers
|   |   |---**myReducer.js** -- This is a reducer, which defines how the redux state can be mutated
|   |   |---**myReducer.test.js**
|   |   |---...
|   |
|   |---thunks
|   |   |---**myThunk.js** -- This is a thunk, responsible for performing an async task and then dispatching one or more actions on the redux store
|   |   |---**myThunk.test.js**
|   |   |---...
|   |
|   |---**store.js** -- This is where the actual redux store is constructed and lives
|​
|---services​
​    |---**myUserService.js** -- This is a collection functions relating to a specific subject to help async tasks and data normalization to be reusable through your actions and thunks
    |---**myUserService.test.js**
    |---...
```
​​​​​For starting a new [react](https://facebook.github.io/react/)​​ project, you should begin by using [​​create-react-app](https://facebook.github.io/react/blog/2016/07/22/create-apps-with-no-configuration.html).  In addition to the dependencies the tool installs by default, you should include the following:

​​* [redux](http://redux.js.org/)​ (manages application state)
* [react-redux](http://redux.js.org/docs/basics/UsageWithReact.html) (links application state with your components)
* [redux-thunk​](https://github.com/gaearon/redux-thunk) (performs async tasks for managing state, i.e. ajax requests)
*​ [normalizr​](https://github.com/paularmstrong/normalizr) (for normalizing your state so it is easier to manage in redux)​

### Optional dependencies for specific use cases:​

* ​[redux-persist​](https://github.com/rt2zz/redux-persist) (useful for offline-first applications -- saves application state to localstorage for quick lookup upon page load)​

### Optional dependencies that are useful for development:

​​* [redux-devtools](https://github.com/gaearon/redux-devtools) (lets you view your application state, send custom actions, rewind actions, etc.)
* [react developer tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en)​ (chrome plugin for inspecting components in the browser)

There is an important distinction inherent in using react and redux: components vs containers.

## Components:

* Are for only display or input purposes
* Do not know anything about redux
* Do not know anything about the data source
* May be composed of other components, but not of containers

## Containers:

* Are for reading or writing data to the redux store
* Are connected to the redux store using react-redux
* Do not know anything about the data source​, besides through thunks
​* Are composed of components or other containers​

### See more about:

​Good folder structure
Testing strategies
Redux best practices​
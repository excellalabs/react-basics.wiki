​​With react, the most sensible testing framework to use is [jest​](https://facebook.github.io/jest/).  That's not to say you can't use others, but considering the ​fact that it's a fully configured testing platform that includes coverage testing and built-in [snapshot testing​](https://facebook.github.io/jest/docs/en/snapshot-testing.html#content), it is unparalleled for use with react.

There are a few different types of things you will want to test in your application.  Laid out below are different testing strategies for each:


# Components
You should have a testing strategy for your components.  Some options are the following:

1. User-oriented testing
   * The only public API for your stateful components are their props
   * Snapshot tests for props (entire public API)
   * Shallow testing for user interactions -- this means to use shallow testing to simulate actual user interactions (clicks, keyboard input, etc.) and test the resulting changes (elements being shown or hidden)
1. Constructive testing
   * Expose not just props, but also a public API to interact with component state
   * Snapshot tests for props of the components
   * Construct actual instances of stateful components and use the public API to affect state -- use render() for creating snapshots
   * Test the private API (methods that should only be called internally to the component) using traditional unit tests
1. Extractive testing
​   * The only public API for your stateful components are their props
   * Your private API is split out into a service that lives alongside the component -- all functions of the service must be pure
   * Deconstruct each component into smaller (stateless) peices which can be snapshot tested independently -- as much of your component as possible should be made stateless
   * Snapshot test each of the small stateless components as well as the main component through their props
   * Test your component service using unit tests

# ​Containers
​​​Your containers should be tested in a similar strategy for your components, but will come with some additional considerations:

* Due to the fact that they are inherently connected to the redux store, you will have to find ways to work with or circumvent this
  * In snapshot tests, you should create a mock redux store to grab the state from, and wrap the container in a `<Provider>` element
  * In shallow tests, you should do the same as above, and use the mocked `dispatch()` function to test expected state modifications
  * In constructive tests, you should construct the **base** component (i.e. before `connect()` is called on it), and pass in mocks of the expected data from the redux store
* ​Note that, unless you mock out the components being used by your containers, all tests of the container would be **integration** tests
​​
# ​​​Reducers
​You ​​should have tests to cover the following cases:

* Seeing the result of action types that can be processed by the reducer
* Making sure that the object that goes in does not get modified (immutability test)
  * This can be accomplished using [deep-freeze​​](https://github.com/substack/deep-freeze)
  * Specifically, attempting to modify a non-writable property _**while in strict mode**_, will throw an exception [[source](http://ecma262-5.com/ELS5_HTML.htm#Section_11.13.1) -- see NOTE under 11.13.1]

# Actions/Thunks
​It is important that the following are tested thoroughly:

* All thunks that call dispatch()
  * Make sure to mock out the dependencies of your thunks (i.e. your services) and test that the correct actions get dispatched with each service response
* All actions that consume services
  * Because of the fact that your data normalization should be shared through your services, you may find the need to consume them in your actions
  * When you do data normalization in your actions, they should be tested to ensure they are consuming the correct normalizer(s)

# Queries
Your redux state queries should be tested thoroughly for the following:

* ​You should ensure that they correctly re-hydrate your data from your normalized redux state using the correct service rehydrators

# API Services
​​​Your API services should be tested, especially their mapping to normalized data and rehydrating from the normalized data
In index.js, we'll be bringing in a few things.

`createStore`, to create the store that will maintain the Redux state
applyMiddleware, to be able to use middleware, in this case thunk
Provider, to wrap the entire application in Redux
thunk, a middleware that allows us to make asynchronous actions in Redux
composeWithDevTools, code that connects your app to Redux DevTools
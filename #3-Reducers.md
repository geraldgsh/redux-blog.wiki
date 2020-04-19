### 1. Combine reducers

Combine all reducers into one root reducer that the store uses, using combineReducers.

```js
reducers/index.js

import { combineReducers } from 'redux'

import postsReducer from './postsReducer'

const rootReducer = combineReducers({
  posts: postsReducer,
})

export default rootReducer
```

### 2. Setup postsReducers

Setup initial state

```js
reducers/postsReducer.js

export const initialState = {
  posts: [],
  loading: false,
  hasErrors: false,
}

export default function postsReducer(state = initialState, action) {
  switch (action.type) {
    default:
      return state
  }
}
```
An action creator function.

### Arguments
1. actionType: _(string)_: A string that will be used for the type of the created actions.

### Returns
A function that receives a payload and returns an action.

#### Example:
```js
const login = createAction('LOGIN')
dispatch(login({user: 'user', password: 'password'}))

// This would dispatch the next object:
{
  type: 'LOGIN',
  payload: {
    user: 'user',
    password: 'password',
  },
}

```
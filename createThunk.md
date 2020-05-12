`createThunk` is a function that returns an action that `thunkMiddleware` will capture and handle.

### Arguments

1. `actionNamePrefix` _(string)_: A string that will be used as a prefix for the dispatched request, error, success, and reset actions.
2. `thunk` _(function)_: A function, usually async, that will be awaited for.

### Returns
A function that can be used as an action creator. It can receive one or more parameters that will be then fed to the thunk.

The returned `actionThunk` also has the following action creators:

- request (action type: ``${actionNamePrefix}_REQUEST``)
- success (action type: ``${actionNamePrefix}_SUCCESS``)
- error   (action type: ``${actionNamePrefix}_ERROR``)
- reset   (action type: ``${actionNamePrefix}_RESET``)

#### Example:

```js
const getProfile = createActionWithThunk(
  'LOGIN',
  async (user, password) => {
    const response = await userService.login({ user, password })
    return response.data
  } 
);

dispatch(getProfile('example', 'example'))
```

This will immediately dispatch `getProfile.request()` before calling the thunk. Then it will dispatch `getProfile.sucess(response.data)` or `getProfile.error(error)` in case an error is thrown inside the thunk.


You can use these to manually dispatch regular actions that match actions automatically dispatched by the middleware when the thunk succeeds or fails.

#### Example:
```js
const getProfile = createActionWithThunk(
   'LOGIN',
    userService.login,
);


dispatch(getProfile.reset())
```
This action creator implements `toString` returning the action name prefix.

The rest of the action creators also implement `toString` returning their respective action names.


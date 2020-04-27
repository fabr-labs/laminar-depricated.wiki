## Installation

```BASH
  yarn add lamnr-labs/lamnr#lamnr-v1.3.1-gitpk
```

## Setup

```JavaScript
import { createFlow } from 'lamnr';

export const flowController = createFlow({ middleware: [] });
```

## Flow steps
Flow steps take 4 properties.
```TypeScript
{
  id: string;
  call: (args: any) => {};
  args?: any;
  onError?: errorMiddleware[]
}
```
At its core, Lamnr does one thing. It takes the function defined on the call method, and calls it with the  optional argument/s from the args property. If the function throws an error, the error is handled by the array of error handling middleware, if any are defined.

```JavaScript
  { id: 'exampleStep', call: ({ x, y }) => console.log(x, y), args: { x: 1, y: 2 }},
  // Is equivalent to 
  console.log(1, 2)
```

## Basic flow
A flow is a function that returns an array of steps to be executed in order. A step's call method can be synchronous, or asynchronous, but it must complete before the next step is started. 

```JavaScript
export function basicFlow() {

  return [
    { id: 'firstStep', call: ({ message }) => console.log(message), args: { message: 'The first step' }},
    { id: 'secondStep', call: ({ message }) => console.log(message), args: { message: 'The second step' }},
  ]
}
```

## Executing a flow
To start a flow, we push it onto the Lamnr call stack via an instance of the `flowController`.

```JavaScript
import { flowController } from '../..';
import { basicFlow } from '../..';

flowController.pushFlow({ flow: basicFlow, args: {} });
```
_We use the same function/args pattern as in the flow steps to pass arguments to the flow to be executed._

## But why?
The reason for this approach to calling otherwise simple functions, is that it allows us to organise our code in a linear fashion, that is, it allows us to construct our controllers in a way that's easy to think about, easy to follow and easy to debug. The code executes just as we read it in the page; top to bottom.

The other advantage of following this pattern is how the functions are called. Before executing each function we pass the step along a chain of predefined middleware. This allows us to do all sorts of cool things. 

## Middleware 
There are two distinct types of middleware in Lamnr. Those that initiate side effects and those that transform the body of the step for convenience. 

**Side effects** can store data, make fetch requests, log to console, collect analytics. Anything that you would consider a side effect to your controller code.

**Transformers** simply take a step as defied in your controller and modify it so we are free to use cleaner, more declarative syntax.

### Examples

Consider making a get request using just the core properties.  

```JavaScript
export function fetchExampleFlow({ id }) {

  return [
    { id: 'nativeFetch', call: fetch, args: `http://some-awesome-service.com/data/${id}` }
  ]
}
```
Using a transformer, we could write this in a more declarative way to help keep things clean and easy to read. The middleware simply watches for the get property, and maps the step to the format above before passing the object along the rest of the middleware chain.

```JavaScript
// Simplified middleware example
export const getMiddleware = next => ({ directive }) => {

  if (directive.get) {
    return next({ directive: { call: fetch, args: directive.get, ...directive }});
  }

  return  next({ directive });
};
```
 Now we can write our step like this. 
```JavaScript
  export function fetchExampleFlow({ id }) {

  return [
    { id: 'declarativeFetch', get: `http://some-awesome-service.com/data/${id}` }
  ]
}
```
_This is a fairly trivial example, but as you'll see, steps can quickly get quite complex and middleware allows us to abstract away that complexity_

## So now what?
OK, so you'll probably want to do something with the data returned by get.

Let's look at a side effect middleware for storing data in Redux.

```JavaScript
// Simplified middleware example
export const reduxStoreMiddleware = store => next => ({ directive }) => {

  // This will be the value returned from the call method. 
  const result = next({ directive });

  // This is the side effect
  if (directive.store) {
    store.dispatch({ type: directive.store, data: result });
  }

  // Return the result as it will be passed through to the rest of the middleware stack. 
  return result;
};
```

 Now we can store the response to our fetch request. 
```JavaScript
  export function fetchExampleFlow({ id }) {

  return [
    { id: 'fetchData', get: `http://some-awesome-service.com/user/${id}`, store: 'SET_USER_DATA' }
  ]
}
```
In reality, the above example would be a bit more complicated as we'd need to define a wrapper around the fetch function to handle errors correctly, but it should give you an idea on how Lamnr works. 



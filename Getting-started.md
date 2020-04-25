## Installation

```BASH
  yarn add lamnr-labs/lamnr#lamnr-v1.3.1-gitpk
```

## Setup

```JavaScript
import { createFlow } from 'lamnr';

export const flowController = createFlow({ middleware: [] });
```

## Basic flow
A flow is a function that returns an array of steps to be executed in order. Steps can be synchronous, or asynchronous, but a step must complete before the next step is started. 

```JavaScript
export function basicFlow() {

  return [
    { id: 'firstStep', call: ({ message }) => console.log(message), args: { message: 'This is the first step' }},
    { id: 'secondStep', call: () => console.log('This is the second step') },
  ]
}


```

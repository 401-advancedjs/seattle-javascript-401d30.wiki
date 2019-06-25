#Hooks
* Let you use React without classes
* use stateful behaviors between different components

## useState
* syntax `import React, { useState } from 'react';`
* it returns the current state and a function to modify the state
* it takes in an initial state
* it can be used multiple times Ex:
`function ExampleWithManyStates() {`
`  // Declare multiple state variables!`
`  const [age, setAge] = useState(42);`
`  const [fruit, setFruit] = useState('banana');`
`  const [todos, setTodos] = useState([{ text: 'Learn Hooks' }]);`
`  // ...`
`}`

## useEffect
* aka side effects of the DOM
* Syntax: `import React, { useState, useEffect } from 'react';`

## Rule of thumb
* Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions
* Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions

## Other hooks
* useContext
* useReducer
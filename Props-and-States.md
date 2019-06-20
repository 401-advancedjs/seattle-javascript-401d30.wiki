`class Welcome extends React.Component {`
  `render() {`
    `return <h1>Hello, {this.props.name}</h1>;`
  `}`
`}`

`setState({ searchTerm: event.target.value })`


* If you need a state in your component you will either need to create a class component or you lift the state up to the parent component and pass it down the functional component via props.

# Why?

* Functional component are much easier to read and test because they are plain JavaScript functions without state or lifecycle-hooks
* You end up with less code
* They help you to use best practices. It will get easier to separate container and presentational components because you need to think more about your component’s state if you don’t have access to setState() in your component
* The React team mentioned that there may be a performance boost for functional component in future React versions


`function ActionLink() {`
  `function handleClick(e) {`
    `e.preventDefault();`
    `console.log('The link was clicked.');`
  `}`
``
  `return (`
    `<a href="#" onClick={handleClick}>`
      `Click me`
    `</a>`
  `);`
`}`

`<form>`
  `<label>`
    `Name:`
   ` <input type="text" name="name" />`
  `</label>`
  `<input type="submit" value="Submit" />`
`</form>`
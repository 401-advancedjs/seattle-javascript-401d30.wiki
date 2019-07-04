* componentDidMount()
* componentDidUpdate()

### Post Component
`import React, { Component } from 'react'`<br>
`import PropTypes from 'prop-types'`<br>
<br>
`export default class Posts extends Component {`<br>
`  render() {`<br>
`    return (`<br>
`      <ul>`<br>
`        {this.props.posts.map((post, i) => (`<br>
`          <li key={i}>{post.title}</li>`<br>
`        ))}`<br>
`      </ul>`<br>
`    )`<br>
`  }`<br>
`}`<br>
<br>
`Posts.propTypes = {`<br>
`  posts: PropTypes.array.isRequired`<br>
`}`<br>
* Form Containers
`import React, {Component} from 'react';  ` <br>
<br>
`/* Import Components */`<br>
`import CheckBox from '../components/CheckBox'; ` <br>
`import Input from '../components/Input';`<br>
`import TextArea from '../components/TextArea';`<br>
`import Select from '../components/Select';`<br>
`import Button from '../components/Button'`<br>
<br>
`class FormContainer extends Component {  `
`  constructor(props) {`
`    super(props);`
``
`     this.state = {`
`      newUser: {`
`        name: '',`
`        email: '',`
`        age: '',`
`        gender: '',`
`        expertise: '',`
`        about: ''`
``
`       },`
``
`      genderOptions: ['Male', 'Female', 'Others'],`
`      skillOptions: ['Programming', 'Development', 'Design', 'Testing']`
``
`    }`
`    this.handleFormSubmit = this.handleFormSubmit.bind(this);`
`    this.handleClearForm = this.handleClearForm.bind(this);`
`  }`
``
`  /* This life cycle hook gets executed when the component mounts */`
``
`  handleFormSubmit() {`
`    // Form submission logic`
`  }`
`  handleClearForm() {`
`    // Logic for resetting the form`
`  }`
`  render() {`
`    return (`
`      <form className="container" onSubmit={this.handleFormSubmit}>`
``
`        <Input /> {/* Name of the user */}`
`        <Input /> {/* Input for Age */} `
`        <Select /> {/* Gender Selection */}`
`        <CheckBox /> {/* List of Skills (eg. Programmer, developer) */}`
`        <TextArea /> {/* About you */}`
`        <Button /> { /*Submit */ }`
`        <Button /> {/* Clear the form */}`
`      </form>`
`    );`
`  }`
`}`
``
`export default FormContainer;`
`}`

* Dummy Components<br>
`const Input = (props) => {`
`    return (  `
`  <div className="form-group">`
`    <label htmlFor={props.name} className="form-label">{props.title}</label>`
`    <input`
`      className="form-input"`
`      id={props.name}`
`      name={props.name}`
`      type={props.type}`
`      value={props.value}`
`      onChange={props.handleChange}`
`      placeholder={props.placeholder} `
`    />`
`  </div>`
`)`
`}`
``
`export default Input;`
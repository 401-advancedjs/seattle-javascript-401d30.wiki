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
`class FormContainer extends Component {  `<br>
`  constructor(props) {`<br>
`    super(props);`<br>
<br>
`     this.state = {`<br>
`      newUser: {`<br>
`        name: '',`<br>
`        email: '',`<br>
`        age: '',`<br>
`        gender: '',`<br>
`        expertise: '',`<br>
`        about: ''`<br>
<br>
`       },`<br>
<br>
`      genderOptions: ['Male', 'Female', 'Others'],`<br>
`      skillOptions: ['Programming', 'Development', 'Design', 'Testing']`<br>
<br>
`    }`<br>
`    this.handleFormSubmit = this.handleFormSubmit.bind(this);`<br>
`    this.handleClearForm = this.handleClearForm.bind(this);`<br>
`  }`<br>
<br>
`  /* This life cycle hook gets executed when the component mounts */`<br>
<br>
`  handleFormSubmit() {`<br>
`    // Form submission logic`<br>
`  }`<br>
`  handleClearForm() {`<br>
`    // Logic for resetting the form`<br>
`  }`<br>
`  render() {`<br>
`    return (`<br>
`      <form className="container" onSubmit={this.handleFormSubmit}>`<br>
<br>
`        <Input /> {/* Name of the user */}`<br>
`        <Input /> {/* Input for Age */} `<br>
`        <Select /> {/* Gender Selection */}`<br>
`        <CheckBox /> {/* List of Skills (eg. Programmer, developer) */}`<br>
`        <TextArea /> {/* About you */}`<br>
`        <Button /> { /*Submit */ }`<br>
`        <Button /> {/* Clear the form */}`<br>
`      </form>`<br>
`    );`<br>
`  }`<br>
`}`<br>
<br>
`export default FormContainer;`<br>
`}`<br>

* Dummy Components<br>
`const Input = (props) => {`<br>
`    return (  `<br>
`  <div className="form-group">`<br>
`    <label htmlFor={props.name} className="form-label">{props.title}</label>`<br>
`    <input`<br>
`      className="form-input"`<br>
`      id={props.name}`<br>
`      name={props.name}`<br>
`      type={props.type}`<br>
`      value={props.value}`<br>
`      onChange={props.handleChange}`<br>
`      placeholder={props.placeholder} `<br>
`    />`<br>
`  </div>`<br>
`)`<br>
`}`<br>
<br>
`export default Input;`<br>
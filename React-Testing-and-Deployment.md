# Static Rendering Enzyme
* Generates HTML from React tree and analyzes resulting HTML structure
* Uses third party library to parse HTML (Cheerio)
* Returns the wrapper instance around the rendered output
* Syntax: `const wrapper = render(<div className="myClass" />);`
# Shallow Rendering Enzyme
* Used to test components as units - to ensure components are not showing behaviors inherited by child components
* Returns the wrapper instance around the rendered output
* Syntax: `shallow(node[, options]) => ShallowWrapper`
# Full mounting Enzyme
* Great for testing higher order components
* Warning: full rendering actually mounts the component in the DOM - beware of how tests can affect one another if they are all using the same DOM.
* Syntax: `mount(node[, options]) => ReactWrapper`
* Returns the wrapper instance around the rendered output
# Snapshot testing
* Used to test UI and make sure it wont change unexpectedly
# AWS
* CodeDeploy for continuous deployment on AWS
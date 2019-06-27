### Important Syntax
* `import { subscribeToTimer } from './api';`

* `constructor(props) {`
* `  super(props);`
* `  state = {`
* `   timestamp: 'no timestamp yet'`
* `  };`
* `    `
* `  subscribeToTimer((err, timestamp) => this.setState({ `
* `    timestamp `
* `  }));`
* `}`
# Exporting methods using nodejs
`const http = require('http');`

`const server = http.createServer((req, res) => {`
  `res.statusCode = 200;`
  `res.setHeader('Content-Type', 'text/plain');`
  `res.end('Hello World\n');`
`});`

# TDD
* It forces you to think
* It makes debugging easier
* It makes coding more fun

### Steps to keep in mind when TDD
* Always write tests that make code fail (Red)
* Always write test that make code pass (Green)
* Use these test to refactor
* Run test with `npm test`
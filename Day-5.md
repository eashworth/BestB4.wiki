We do our second sprint Demo and have some challenges with back end automated testing coverage to resolve.

We have separated the front end and backend in separate repo's and are using Cypress for feature tests.

### Cypress

$ npm install -g typescript

$ npm install cypress --save-dev

_______________________
In cypress.json

{
"baseUrl": "http://localhost:3000"
}
____________________

$ node_modules/.bin/cypress open
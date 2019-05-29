# RESTful Node API Server
* Create a folder to store your server
* Build a simple express server
* Connect to DB - SQLite for something quick
* Create initializeDatabase function (async)
* Create an Authorization Server
* * Authenticate and authorize users
* * Store data about them
* * Perform password-based and social login
* * Secure your application with multi-factor auth
* Create tokens to verify users

# OAuth 2 Simplified
* Four roles: Client, Resource Server, Authorization Server, Resource Owner
## Before you begin...
* Step1: register the app
* Step2: redirect URI to begin with https
* Step3: create a client ID and secret
## Authorization
* Step1: Get grant type - Auth Code, Password, Credentials, or Implicit
* Step2: Create a log in link (contains response_type, client_id, redirect_uri, scope, state)
* Step3: Token exchange (contains grant_type, code, redirect_uri, client_id, client_secret)

# OAuth1
* Uses crypto requirements instead of HTTPS
* Bad user experience (requires users to obtain a token)
* Does not scale well - difficult to sync data, uses shared storage, requires API to have access to secret

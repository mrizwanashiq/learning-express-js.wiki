# Installation
This is a **Node.js** module available through the **npm registry**.

Before installing, **download and install Node.js**. Node.js 0.10 or higher is required.

If this is a brand new project, make sure to create a package.json first with the `npm init` command.

Installation is done using the npm install command:

`npm install express`


# Basic Code

> First, we'll import express to our project

import express from ('express')

> Then, we'll assign `express()` to the `app`, and we'll app through the project

const app = express()

> Here, we are creating a simple get type API, that will just return `Hello World`

app.get('/', function (req, res) {

   res.send('Hello World')

})

> The app.listen() function is used to bind and listen the connections on the specified host and port.

app.listen(3000)
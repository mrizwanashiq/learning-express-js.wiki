# Introduction

REST APIs are an industry-standard way for web services to send and receive data. They use HTTP request methods to facilitate the request-response cycle and typically transfer data using JSON, and more rarely - HTML, XML, and other formats.

For the sake of simplicity, I won't be using a database, so you don't need experience using one. We will use a simple JavaScript array to store our data instead.

# HTTP Request Types
There are a few types of HTTP methods that we need to grasp before building a REST API. These are the methods that correspond to the CRUD tasks:

* POST: Used to submit data, typically used to create new entities.
* GET: Used to request data from the server, typically used to read data.
* PUT: Used to completely replace the resource with the submitted resource, typically used to update data.
* PATCH: Used to update the resource with the submitted resource, typically used to update data.
* DELETE: Used to delete an entity from the server.

# Building a REST API with Node and Express
## Adding Books
Now we can start building our app. Create a new file called book-api.js:

    // Importing package
    import express from 'express';
    import bodyParser from 'body-parser';
    import cors from 'cors';

    const app = express();
    const port = 3000;

    // Where we will keep books
    let books = [];

    // Configuring middlewares
    app.use(cors());
    app.use(bodyParser.urlencoded({ extended: false }));
    app.use(bodyParser.json());

    // POST API
    app.post('/book', (req, res) => {
        // We will be coding here
    });

    app.listen(port, () => console.log(`Hello world app listening on port ${port}!`));


As you can see, we can configure body-parser by importing it and passing it to the `app.use` method, which enables it as middleware to the Express app instance.

We will be using the books array to store our collection of books, simulating a database.

There are a few types of HTTP request body types. For example, `application/x-www-form-urlencoded` is the default body type for forms, whereas `application/json` is something we'd use when requesting a resource using jQuery or the backend REST client.

What the `body-parser` middleware will be doing is grabbing the HTTP body, decoding the information, and appending it to the `req.body`. From there, we can easily retrieve the information from the form - in our case, a book's information.

Inside the `app.post` method let's add the book to the book array:

    app.post('/book', (req, res) => {
       const book = req.body;

       // Output the book to the console for debugging
       console.log(book);
       books.push(book);

       res.send('Book is added to the database');
    });

## Getting All Books

Now let's create an endpoint to get all the books from the API:

    app.get('/books', (req, res) => {
        res.json(books);
    });

Restart the server. If the server is already running press Ctrl + C to stop it first. Add some books and open `http://localhost:3000/books` in your browser. You should see a JSON response with all the books that you've added.


## Retrieving a Book by ID

If we'd like to display a specific book to the user, we'll need a way to retrieve it from the database (or the array, in our case). This is always done by a key specific to that entity. In most cases, each entity has a unique id that helps us identify them.

In our case, each book has an ISBN which is unique by nature, so there's no need for another id value.

This is typically done by parsing the URL parameter for an id and searching for the book with the corresponding id.

For example, if the ISBN is 9781593275846 the URL would look like, `http://localhost:3000/book/1`:

    app.get('/book/:id', (req, res) => {
        // Reading ID from the URL
        const id = req.params.id;

        // Searching books for the id
        for (let book of books) {
            if (book.id === id) {
                res.json(book);
                return;
            }
        }

        // Sending 404 when not found something is a good practice
        res.status(404).send('Book not found');
    });

## Deleting Books
When deleting entities, we typically delete them one by one to avoid big accidental data loss. To delete items, we use the HTTP `DELETE` method and specify a book using its ISBN number, just like how we retrieved it:

    app.delete('/book/:isbn', (req, res) => {
        // Reading id from the URL
        const id = req.params.id;

        // Remove item from the books array
        books = books.filter(i => {
            if (i.id !== id) {
                return true;
            }
            return false;
        });

        res.send('Book is deleted');
    });

 We are using the `app.delete` method to accept `DELETE` requests. We have also used the array `filter` method to filter out the book with the relevant ISBN to remove it from the array.

## Editing Books
Very similar to deleting entities, updating them requires us to snatch a specific one, based on the ISBN and then send either a `PATCH` or `PUT` HTTP call with the new information.

Let's go back to our book-api.js file:

First I'll do `PUT`, where I'll replace book's data with new one
    app.put('/book/:isbn', (req, res) => {
        // Reading id from the URL
        const id = req.params.id;
        const book = req.body;

        // Remove item from the books array
        for (let i = 0; i < books.length; i++) {
            let book = books[i]
            if (book.id === id) {
                books[i] = book;
            }
        }

        res.send('Book is replace');
    });

Now `PATCH`, where I'll update book's data
    app.patch('/book/:id', (req, res) => {
        // Reading id from the URL
        const id = req.params.id;
        const book = req.body;

        // Remove item from the books array
        for (let i = 0; i < books.length; i++) {
            let book = books[i]
            if (book.id === id) {
                books[i] = {...book[i], ...book};
            }
        }

        res.send('Book is update');
    });

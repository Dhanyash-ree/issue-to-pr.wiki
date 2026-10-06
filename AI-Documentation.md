# Issue-to-Pr

## Project Overview

**Issue-to-Pr** is a simple Node.js application that serves as a contact form and user sign-up page. The app uses Express for routing and handling HTTP requests.

## Features

1. **Contact Form**: Users can fill out a form to submit their details.
2. **User Sign-Up Form**: Users can register for an account by providing their username and password.

## File Structure

```
issue-to-pr/
├── README.md
├── app.js
└── controllers/
    ├── contact.controller.js
    └── user.controller.js
├── models/
    ├── contact.model.js
    └── user.model.js
├── routes/
    ├── contact.routes.js
    └── user.routes.js
├── views/
    ├── index.html
    ├── login.html
    └── signup.html
└── lib/
    └── navbar.js
```

## How it Works

1. **Express Setup**: The `app.js` file sets up the Express application and defines routes for different functionalities.
2. **Controllers**: Controllers handle business logic, such as validating user input and interacting with the database.
3. **Models**: Models define the data structure and provide methods for manipulating the database.
4. **Routes**: Routes map HTTP requests to specific controllers and handlers.

## Usage Instructions

1. **Install Dependencies**:
    ```bash
    npm install
    ```

2. **Run the Application**:
    ```bash
    node app.js
    ```

3. **Access Applications**:
    - Open `http://localhost:3000/` to view the Contact page.
    - Open `http://localhost:3000/login.html` to sign up for an account.

This is a basic implementation of the Issue-to-Pr application. You can expand it by adding more features, such as database integration, user authentication, and more complex forms.
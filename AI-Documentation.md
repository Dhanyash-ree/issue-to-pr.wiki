# Issue to PR

## Project Overview

This project is a simple web application that allows users to sign up and manage their accounts. It includes basic user registration, login functionality, and a navigation bar.

## Features

1. **Sign Up**: Users can create new accounts by providing their username and password.
2. **Login**: Users can log in using their registered credentials.
3. **Navigation Bar**: A simple navigation bar with links to Home, About Us, and Contact Us pages.
4. **Basic Styling**: The application has a clean and professional style using CSS.

## File Structure

```
issue-to-pr/
├── app.js
└── contact.html
├── index.html
├── Login.html
├── navbar.js
├── script.js
├── signup.html
└── style.css
```

### `app.js`
```javascript
const express = require("express");
const userRoutes = require("./routes/userRoutes");

const app = express();

app.use(express.json());
app.use("/users", userRoutes);

app.listen(3000, () => {
  console.log("Server running");
});
```

### `contact.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact</title>
</head>
<body>
    <h1>Contact Us</h1>
    <p>You can contact us through the email address provided below.</p>
    <a href="#" class="contact-email">contact@example.com</a>
</body>
</html>
```

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
    <title>SignUp</title>
</head>
<body>
    <div class="container">
        <h1>SignUp</h1>
        <form>
            <input type="text" placeholder="Username" required>
            <input type="password" placeholder="Password" required>
            <div class="remember-me">
                <input type="checkbox" id="remember">
                <label for="remember">Remember me</label>
            </div>
            <button type="submit" class="login-btn">SIGN UP</button>
            <a href="#" class="forget-password">Forget Password</a>
        </form>
        <p>Already a member? <a href="#">Login now</a></p>
    </div>
</body>
</html>
```

### `Login.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login</title>
</head>
<body>
    <form id="loginForm">

<input type="text" id="username">
<input type="password" id="password">

<button>Submit</button>

</form>
</body>
</html>
```

### `navbar.js`
```javascript
function loadNavbar() {
    console.log("Loading navbar...");

    const navBar = document.createElement('div');
    navBar.className = 'navbar';

    const homeLink = document.createElement('a');
    homeLink.href = '#home';
    homeLink.textContent = 'Home';

    const aboutLink = document.createElement('a');
    aboutLink.href = '#about'; // Update the URL to match the new About page
    aboutLink.textContent = 'AboutuS'; // Corrected the text

    const contactUsLink = document.createElement('a');
    contactUsLink.href = '#contact-us';
    contactUsLink.textContent = 'Contact Us';

    navBar.appendChild(homeLink);
    navBar.appendChild(aboutLink); // Update to append the new about link
    navBar.appendChild(contactUsLink);

    document.body.appendChild(navBar);
}
```

### `script.js`
```javascript
// Add your JavaScript code here
```

### `signup.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SignUp form</title>
</head>
<body>
    <form id="signupForm">

<input type="text" id="name">
<input type="email" id="email">

<button>Submit</button>

</form>
</body>
</html>
```

### `style.css`
```css
body {
    font-family: Arial, sans-serif;
    background-color: #4a90e2;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.container {
    background: white;
    border-radius: 10px;
    padding: 20px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
    width: 300px;
}

h1 {
    text-align: center;
    margin-bottom: 20px;
}

input[type="text"],
input[type="password"] {
    width: 100%;
    padding: 10px;
    margin-bottom: 15px;
    border: 1px solid #ccc;
    border-radius: 5px;
}

.remember-me {
    display: flex;
    align-items: center;
    margin-bottom: 20px;
}

.login-btn {
    width: 100%;
    padding: 12px;
    border: none;
    border-radius: 5px;
    background: linear-gradient(to right, #ff5858, #f09819);
    color: white;
    font-size: 16px;
    cursor: pointer;
}

.forget-password {
    display: block;
    text-align: center;
    margin-top: 10px;
    color: #4a90e2;
    text-decoration: none;
}

.forget-password:hover {
    text-decoration: underline;
}

p {
    text-align: center;
}
```

## How it works

The project uses Node.js with Express as the framework. The `app.js` file sets up the server and routes for user operations. The `navbar.js` file defines the navigation bar functionality, which is used in various pages of the application.

The `index.html`, `Login.html`, and `signup.html` files contain the HTML structure for different pages of the web application. The `contact.html` file contains contact information about the project.

The CSS styles defined in `style.css` provide a clean and professional look to the application.

## Usage Instructions

1. **Clone the repository**: 
   ```bash
   git clone https://github.com/username/repo-name.git
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the server**:
   ```bash
   node app.js
   ```

4. **Open in browser**: Visit `http://localhost:3000` to see the application.

5. **Use the features**: Explore the different pages and functionalities as described in the project documentation.
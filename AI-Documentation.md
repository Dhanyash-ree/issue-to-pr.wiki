# Issue to PR Project Wiki

## Project Overview

Welcome to the Issue to PR project! This is a simple web application that allows users to manage issues and pull requests. The project uses Express.js for server-side development, HTML for front-end structure, CSS for styling, and JavaScript for functionality.

## Features

1. **User Management**: Users can sign up, log in, and access their profile.
2. **Issue Management**: Users can create, view, and manage issues within the project.
3. **Pull Request Management**: Users can create, view, and manage pull requests submitted by others.
4. **Notification System**: Notifications will be sent to users when there are new issues or pull requests.

## File Structure

```
repos/
    issue-to-pr/
        index.html
        navbar.js
        script.js
        signup.html
        style.css
        routes/
            userRoutes.js
        app.js
        contact.html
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
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
        }
        form {
            margin-top: 20px;
        }
        label, input {
            display: block;
            margin-bottom: 10px;
        }
        button {
            background-color: #4CAF50;
            color: white;
            padding: 10px 20px;
            border: none;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h2>Contact Us</h2>
    <form id="contactForm">
        <label for="name">Name:</label><br>
        <input type="text" id="name" name="name"><br>
        <label for="email">Email:</label><br>
        <input type="email" id="email" name="email"><br>
        <label for="phone">Phone Number:</label><br>
        <input type="tel" id="phone" name="phone"><br>
        <button type="submit">Submit</button>
    </form>

    <script>
        document.getElementById('contactForm').addEventListener('submit', function(event) {
            event.preventDefault();

            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const phone = document.getElementById('phone').value;

            if (!/^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/.test(email)) {
                alert('Invalid Email format. Please enter a valid email address.');
                return;
            }

            alert(`Name: ${name}\nEmail: ${email}\nPhone Number: ${phone}`);
        });
    </script>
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
    <title>Login</title>
</head>
<body>
    <div class="container">
        <h1>Login</h1>
        <form>
            <input type="text" placeholder="Username" required>
            <input type="password" placeholder="Password" required>
            <label>
                <input type="checkbox"> Remember me
            </label>
            <button type="submit">LOG IN</button>
        </form>
        <a href="#" class="forgot-password">Forget Password</a>
        <p>Not a member? <a href="#">Sign up now</a></p>
    </div>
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
// Your JavaScript code here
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
    background-color: #007bff;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.container {
    background-color: white;
    border-radius: 10px;
    padding: 20px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    width: 300px;
    text-align: center;
}

h1 {
    font-size: 24px;
    margin-bottom: 20px;
}

input[type="text"],
input[type="password"] {
    width: 100%;
    padding: 10px;
    margin: 10px 0;
    border: 1px solid #ccc;
    border-radius: 5px;
}

label {
    display: block;
    margin: 10px 0;
}

button {
    width: 100%;
    padding: 10px;
    background: linear-gradient(90deg, #ff7e5f, #feb47b);
    border: none;
    border-radius: 5px;
    color: white;
    font-size: 16px;
    cursor: pointer;
}

.forgot-password {
    display: block;
    margin-top: 10px;
    color: #007bff;
    text-decoration: none;
}

p {
    margin-top: 20px;
}
```
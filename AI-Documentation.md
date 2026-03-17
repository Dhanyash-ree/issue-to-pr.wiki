```
FILE: repos\issue-to-pr\app.js
```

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

```
FILE: repos\issue-to-pr\conatct.html
```

```html
<!DOCTYPE html>
<html>
<head>
  <title>Contact Us</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<h1>Contact Us</h1>


<p id="message"></p>

<script src="script.js"></script>


</body>
</html>
```

```
FILE: repos\issue-to-pr\index.html
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Homepage</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<h1>Welcome to protothon</h1>


<p id="message"></p>

<script src="script.js"></script>


</body>
</html>
```

```
FILE: repos\issue-to-pr\navbar.js
```

```javascript
function loadNavbar() {
    console.log("Loading navbar...");

    const navBar = document.createElement('div');
    navBar.className = 'navbar';

    const homeLink = document.createElement('a');
    homeLink.href = '#home';
    homeLink.textContent = 'Home';

    const aboutLink = document.createElement('a');
    aboutLink.href = '#about';
    aboutLink.textContent = 'About';

    const contactUsLink = document.createElement('a');
    contactUsLink.href = '#contact-us';
    contactUsLink.textContent = 'Contact Us';

    navBar.appendChild(homeLink);
    navBar.appendChild(aboutLink);
    navBar.appendChild(contactUsLink);

    document.body.appendChild(navBar);
} 
```

```
FILE: repos\issue-to-pr\script.js
```

```javascript
// Script file content here
```

```
FILE: repos\issue-to-pr\signup.html
```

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

```
FILE: repos\issue-to-pr\style.css
```

```css
body{
  font-family: Arial;
  padding: 30px;
}

input{
  padding: 8px;
  margin: 5px;
}

button{
  padding: 8px 15px;
  background: blue;
  color: white;
  border: none;
}
```
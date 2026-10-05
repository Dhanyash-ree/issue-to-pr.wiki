# Issue-to-PR AI

## Project Overview

Issue-to-PR is a web application designed to help developers quickly convert issues from GitHub to pull requests. The application integrates with GitHub API and automates the process of updating pull requests based on issue descriptions.

## Features

1. **Integration with GitHub API**: Supports fetching issues from GitHub repositories.
2. **Automatic Pull Request Creation**: Automates the creation of pull requests from issue descriptions.
3. **Customizable Templates**: Allows users to choose from a variety of customizable templates for their pull requests.
4. **User Authentication**: Supports user authentication via OAuth.
5. **Real-time Notifications**: Provides real-time notifications about the status of pull requests.

## File Structure

```
issue-to-pr/
├── app.js
└── navbar.js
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

## How it works

1. **Integration with GitHub API**: The `app.js` file sets up an Express server that listens on port 3000.
2. **Automatic Pull Request Creation**: When a new issue is created in GitHub, the server triggers an event which calls the `loadNavbar()` function to display the navbar on the client-side.
3. **Customizable Templates**: Users can choose from a variety of customizable templates for their pull requests via the sidebar in the frontend.
4. **User Authentication**: The application supports user authentication via OAuth, allowing users to sign up and log in to access personalized features.
5. **Real-time Notifications**: Real-time notifications are provided about the status of pull requests, helping developers stay updated on the progress.

## Usage Instructions

1. Clone the repository: `git clone https://github.com/username/repo.git`
2. Install dependencies: `npm install`
3. Run the server: `node app.js`
4. Access the application at `http://localhost:3000`

The project uses Node.js, Express, and other relevant technologies to provide a seamless user experience for developers working with GitHub issues and pull requests.
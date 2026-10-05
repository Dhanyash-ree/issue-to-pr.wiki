```markdown
# Issue-to-PR AI

## Project Overview

Issue-to-PR AI is a web application designed to automate the process of creating pull requests in software development projects. It allows developers to focus on writing code and getting feedback from other team members, rather than spending time manually creating and submitting pull requests.

## Features

1. **User Authentication**: Users can sign up, log in, and manage their profiles.
2. **Issue Tracking**: Users can create, view, and comment on issues in the project.
3. **Pull Request Creation**: Users can create pull requests based on the issues they have been assigned to.
4. **Notification System**: The application sends notifications about new issues and pull requests to the users' email.

## File Structure

```
issue-to-pr/
├── app.js
├── contact.html
├── Contact.html
├── index.html
├── navbar.js
├── script.js
├── signup.html
└── style.css
```

## How it Works

The project is structured as follows:

- **app.js**: The main entry point of the application. It sets up the Express server and defines routes for user authentication, issue tracking, pull request creation, and notification system.
- **contact.html** and **Contact.html**: Basic HTML files that contain contact information and a form for users to submit their contact requests.
- **index.html**: The main home page of the application. It includes a welcome message and a call to action to create an issue or pull request.
- **navbar.js**: JavaScript file that dynamically loads the navbar component based on user authentication status.
- **script.js**: Main script file for the application, including logic for handling form submissions and updating the UI.
- **signup.html**: Basic HTML file that contains a sign up form for new users.

## Usage Instructions

1. Clone the repository from GitHub:
   ```bash
   git clone https://github.com/yourusername/issue-to-pr.git
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the server:
   ```bash
   node app.js
   ```

4. Open your browser and navigate to `http://localhost:3000` to see the application in action.

## Contributing

If you are interested in contributing, feel free to open an issue or submit a pull request.

**License**

This project is licensed under MIT License.
```
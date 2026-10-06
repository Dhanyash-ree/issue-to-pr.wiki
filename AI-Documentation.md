# Issue-to-PR

## Project Overview

Issue-to-PR is a web application built with Node.js and Express. It allows users to create pull requests for a project by providing a URL of the issue they want to work on.

## Features

1. **User Authentication**:
   - Users can register and login using their email addresses.
   - Once logged in, users can view and manage their pull requests.

2. **Pull Request Creation**:
   - Users can submit a new pull request by providing the URL of an issue they want to work on.
   - Pull requests are automatically created in the project repository based on the provided issue URL.

3. **Issue Viewing**:
   - Users can view the details of issues submitted by other users.

4. **Project Management**:
   - The application provides a dashboard where administrators can manage projects and their pull requests.

## File Structure

```
issue-to-pr/
├── app.js
└── scripts/
    ├── navBar.js
    └── script.js
```

### How it works

1. **App Initialization**: The `app.js` file initializes the Express application and sets up middleware for handling JSON data and static files.

2. **Route Setup**:
   - `/users`: Handles user authentication and management.
   - `/signup`: Renders a sign-up form where users can create new accounts.
   - `/login`: Renders a login form where users can log in to their accounts.
   - `/pr/create`: Creates a pull request based on the provided issue URL.

3. **File Loading**:
   - `loadNavbar`: Generates and appends a navigation bar to the HTML document, including links for Home, About Us, and Contact Us.

4. **Form Submission**:
   - The sign-up form posts data to the `/signup` route, and the login form posts data to the `/login` route.
   - Upon successful submission, the user is redirected to their dashboard or another relevant page.

5. **Pull Request Creation**:
   - When a user submits the signup form, they are redirected to the sign-up confirmation page.
   - After signing up successfully, the user can navigate to the pull request creation page by clicking the "Create Pull Request" button on the dashboard.

## Usage Instructions

1. **Installation**:
   ```
   git clone https://github.com/yourusername/issue-to-pr.git
   cd issue-to-pr
   npm install
   ```

2. **Running the Application**:
   ```
   node app.js
   ```

3. **Accessing the Application**:
   Open a web browser and navigate to `http://localhost:3000` to access the Issue-to-PR application.

4. **Login/Register**:
   You can sign up or log in using your credentials on the login/signup pages.

5. **Creating Pull Requests**:
   Once logged in, you can create pull requests for issues by clicking the "Create Pull Request" button on the dashboard.

6. **Viewing Issues**:
   After creating a pull request, the user will be redirected to the issue details page where they can view and manage their pull requests.

## Contributing

Contributions are welcome! Fork this repository, make your changes, and submit a pull request.

---

Note: The provided code snippets are placeholders and should be replaced with actual implementation details based on the project requirements.
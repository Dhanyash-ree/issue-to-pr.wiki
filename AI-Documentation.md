# Issue-to-PR AI

## Project Overview

Issue-to-PR is a tool that automates the process of creating pull requests from issues. This project uses natural language processing (NLP) and machine learning algorithms to analyze issue titles and body text, identify relevant code changes, and generate appropriate PR descriptions.

### Features

1. **Title Analysis**: Analyzes issue title to determine if it is a good candidate for a PR.
2. **Body Text Analysis**: Analyzes issue body text to extract relevant changes and identify the impacted files.
3. **Code Changes Extraction**: Uses NLP techniques to extract code changes from the issue body text.
4. **PR Description Generation**: Generates a PR description based on the extracted information, including context, impact analysis, and suggested changes.

### File Structure

The project structure is as follows:

- `repos/issue-to-pr/app.js`: Main server file that sets up the Express application.
- `repos/issue-to-pr/conatct.html`: HTML file for the contact us page.
- `repos/issue-to-pr/index.html`: HTML file for the homepage with a navigation bar.
- `repos/issue-to-pr/navbar.js`: JavaScript file for handling navigation bar logic.
- `repos/issue-to-pr/script.js`: JavaScript file for general project scripts.
- `repos/issue-to-pr/signup.html`: HTML file for the signup form.

### How it Works

1. **App Initialization**: The `app.js` file sets up the Express application, loads the necessary modules (`express` and `userRoutes`), and defines the server listening port.
2. **Routes**: The `app.js` file sets up routes for different endpoints such as `/users`, which is used to handle user-related operations.
3. **Navbar**: The `navbar.js` file defines a function `loadNavbar()` that creates a navigation bar with links to different pages.
4. **Script Execution**: The `script.js` file contains general project scripts and logic, but no specific actions are defined here.
5. **Signup Page**: The `signup.html` file is the HTML structure for the signup form.

### Usage Instructions

1. **Clone the Repository**: Clone the repository from GitHub to your local machine.
2. **Install Dependencies**: Install all the required dependencies using npm by running `npm install`.
3. **Run the Server**: Start the server by running `node app.js`.
4. **Access the Homepage**: Open the browser and navigate to `http://localhost:3000` to view the homepage with a navigation bar.
5. **Navigate to About Us Page**: Click on the "AboutuS" link in the navbar to access the about us page.
6. **Login or Sign Up**: You can sign up or log in using the signup form provided.

This project provides an initial structure and basic functionality for creating pull requests from issues, which can be expanded with more features and improved user experience.
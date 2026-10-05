# Issue-to-PR AI

## Project Overview

Issue-to-PR AI is a web-based application that automates the process of creating pull requests for issues in GitHub. It utilizes Natural Language Processing (NLP) and machine learning algorithms to analyze user queries, extract relevant information, and generate high-quality pull request descriptions.

## Features

1. **User-friendly Interface**: The homepage provides an intuitive interface with navigation links to different sections such as Home, About, and Contact Us.
2. **Automatic Pull Request Generation**: Users can submit issues directly from the application, and Issue-to-PR AI will automatically generate a pull request description based on the issue details.
3. **Feedback Mechanism**: The system collects user feedback and provides suggestions for improvement to enhance the user experience.
4. **Security Measures**: The application uses HTTPS for secure data transmission and implements input validation and sanitization to protect user information.

## File Structure

```
issue-to-pr/
├── .gitignore
├── README.md
├── package.json
├── app.js
├── contact.html
├── index.html
├── navbar.js
├── script.js
└── signup.html
    └── style.css
```

## How it works

1. **User Interface**: The application loads the navbar, which provides links to Home, About, and Contact Us.
2. **Homepage**: On the homepage, users can submit issues directly by entering the issue details in the form provided. The system automatically generates a pull request description based on the issue details.
3. **Automatic Pull Request Generation**: The system uses NLP algorithms to analyze the user query and extract relevant information such as the repository name, branch name, and issue title. It then generates a high-quality pull request description that captures the essence of the issue.
4. **Feedback Mechanism**: The system collects user feedback and provides suggestions for improvement to enhance the user experience.

## Usage Instructions

1. **Installation**: Clone the project from the GitHub repository.
2. **Setup Environment**: Install Node.js and npm on your machine.
3. **Install Dependencies**: Run `npm install` in the project directory to install all dependencies.
4. **Start Server**: Run `node app.js` to start the server.
5. **Access Application**: Open a web browser and navigate to `http://localhost:3000`.

By following these steps, you can start using Issue-to-PR AI to automate the process of creating pull requests for issues in GitHub.
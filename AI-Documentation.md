# Issue-to-PR AI

## Project Overview

Issue-to-PR AI is a web application that utilizes AI and machine learning to enhance the process of creating pull requests in GitHub. The main features include:

1. **Automated Pull Request Analysis:** The application uses natural language processing (NLP) and machine learning algorithms to analyze code changes, providing insights into potential issues or improvements.
2. **User-Friendly Interface:** A simple and intuitive web interface allows users to create pull requests easily without needing extensive technical knowledge.
3. **Integration with GitHub:** The application seamlessly integrates with GitHub, making it easy for developers to submit their changes directly from the web.

## Features

- **Code Analysis:** Analyzes code changes for potential issues or improvements.
- **Pull Request Submission:** Easy submission of pull requests via the web interface.
- **User Authentication:** Supports user authentication using GitHub OAuth.
- **Real-time Updates:** Provides real-time updates on the analysis results.

## File Structure

The project is structured as follows:

```
repos/
├── app.js
├── contact.html
├── Contact.html
├── index.html
├── Login.html
└── navbar.js
└── script.js
└── signup.html
└── style.css
```

### How it Works

1. **Code Analysis:**
   - The `app.js` file sets up an Express server and defines routes for user-related operations.
   - The `/users` route handles HTTP requests to create or retrieve user profiles.

2. **Pull Request Submission:**
   - The `index.html` file contains the main page of the application, including a form for submitting pull requests.
   - The `script.js` file manages the form submission process and communicates with the server using AJAX.

3. **User Authentication:**
   - The `signup.html` file allows users to register and log in to the application.
   - The `navbar.js` file handles the navigation links on the main page, which are dynamically added based on user authentication status.

4. **Real-time Updates:**
   - The application uses server-side rendering (SSR) to ensure that the interface is rendered quickly even when the analysis results are being fetched from the server.
   - Real-time updates can be achieved by periodically fetching new data from the server and updating the UI accordingly.

## Usage Instructions

1. **Install Dependencies:**
   ```bash
   npm install express axios
   ```

2. **Run the Server:**
   ```bash
   node app.js
   ```

3. **Access the Application:**
   Open a web browser and navigate to `http://localhost:3000`.

4. **Create a Pull Request:**
   Use the provided form on the main page to submit your code changes.

5. **Login and Sign Up:**
   Navigate to the appropriate pages to create an account and log in using GitHub OAuth.

6. **Real-time Updates:**
   The application will automatically update the analysis results as they are available from the server.

By following these steps, you can effectively use Issue-to-PR AI to improve your workflow and enhance the quality of your code contributions.
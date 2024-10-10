# Login Feature

## Overview

The LoginFormLayout component handles user login functionality. It integrates react-hook-form for form validation and Redux for managing the authentication state. It allows users to submit their username and password to log in.

## Code Breakdown

### Form Setup:
- Utilizes react-hook-form to manage the form state.
- The form includes two input fields: username and password.
- Form validation ensures that both fields are filled in before submission.

### Form Submission:
- On form submission, the handleLogin function dispatches the login action with the provided form data (username, password).
- The action is sent to Redux to handle authentication.

### Error Handling:
- Form validation errors (e.g., empty fields) are shown below the respective input fields.
- sessionError from the Redux state is displayed if the login fails (e.g., incorrect credentials).

### UI and Styling:
- The form includes basic input fields and a submit button.
- Errors are displayed in a red-colored form__error message for better user experience.
- A link to the signup page is available if the user doesn't have an account.

## Key Code Snippets

### Form Validation Example:

```jsx
<input
  type="text"
  placeholder="Enter your username"
  className={`form__input ${
    errors.username ? "form__input--error" : ""
  }`}
  {...register("username", { required: true })}
/>
{errors.username && <p className="form__error">Username field cannot be empty</p>}
```

### Error Handling Example:

```jsx
{sessionError && <p className="form__error">{sessionError}</p>}
```

## Dependencies

- react-hook-form: For form handling and validation.
- react-redux: For dispatching actions and accessing the authentication state.
- react-router-dom: For navigation between the login and signup pages.

## Usage

1. Navigate to /login.
2. Enter the username and password.
3. Click the "Signin Now" button to submit the form.
4. If successful, the user is logged in; if there is an error, an error message will be displayed.

# Signup Feature

## Overview

The SignupFormLayout component handles user registration. It allows users to input their username, name, and password to create an account. The form uses react-hook-form for validation and Redux for handling the registration process.

## Code Breakdown

### Form Setup:
- Uses react-hook-form to manage the input and validation of the form fields.
- The form includes three fields: username, name, and password.
- Basic validation ensures all fields are required.

### Form Submission:
- On submission, the handleSignup function dispatches the signup action with the entered data.
- The data is sent to the Redux store for creating a new user account.

### Error Handling:
- Validation errors are shown below the respective input fields (e.g., empty fields).
- Displays sessionError from Redux if account creation fails.

### UI and Styling:
- The form consists of input fields for the user's username, name, and password, followed by a submit button.
- The user can navigate to the login page if they already have an account using the provided link.

## Key Code Snippets

### Form Validation Example:

```jsx
<input
  type="text"
  placeholder="Username"
  className={`form__input ${
    errors.username ? "form__input--error" : ""
  }`}
  {...register("username", { required: true })}
/>
{errors.username && <p className="form__error">Username is required</p>}
```

### Error Handling Example:

```jsx
{sessionError && <p className="form__error">{sessionError}</p>}
```

## Dependencies

- react-hook-form: For managing form states and validation.
- react-redux: For dispatching the signup action and accessing the state.
- react-router-dom: For linking between the signup and login pages.

## Usage

1. Navigate to /signup.
2. Fill in the username, name, and password fields.
3. Click the "Sign Up" button to submit the form.
4. If successful, the user account is created; otherwise, an error message will appear.

# Common Features

- Both components use Redux to manage the authentication state and handle errors.
- Form validation ensures that required fields are not left empty.
- The user experience is improved by displaying relevant error messages.
# Component: ChangePassword
## Overview
The ChangePassword component provides users with a form to change their password. It allows users to input their current password and a new password, and upon submission, the data is dispatched to the backend for validation and updating. If there are any errors, such as missing input or a session error, the component displays appropriate error messages to the user.
### Key Features
* Password Input Validation
* Error Handling
* Redux Integration
## Props and Hooks
### React Hook Form:
* useForm: Handles form state, input validation, and submission.
* register: Registers the input fields (current_password and new_password) for form validation.
* handleSubmit: Wraps the handleLogin function to be executed upon form submission.
* formState.errors: Tracks form errors, such as when required fields are missing.
### Redux Hooks:
* useDispatch: Allows dispatching actions (e.g., dispatching the login action).
* useSelector: Retrieves the sessionError state from the Redux store, which is used to display an error message if the password change fails.
## Functions
### handleLogin:
A callback function that handles form submission.
Takes the form data (current_password and new_password) and dispatches it to the login action.

## Usage
This component is primarily used on pages where users are expected to change their passwords securely. It should be placed in a secure area of the application where the user is already authenticated.
## Dependencies
* React: For component-based structure and rendering.
* React Hook Form: For managing the form state and validation (react-hook-form).
* Redux: For managing global state and dispatching actions (react-redux).


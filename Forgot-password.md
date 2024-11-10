# Purpose
Allows users to reset their password by sending a reset link to their username

## Code:
const handleForgotPassword = async () => {
  const response = await fetch('/api/forgot-password', {
    method: 'POST',
    body: JSON.stringify({ email }),
  });
  const data = await response.json();
  if (data.success) {
    // Show success message
  } else {
    // Show error message
  }
};

### Functionalities:
This function triggers when the user submits the form. It basically prevents the default form submission with event.preventDefault().
And next Sends a POST request to the backend /api/forgot-password endpoint with the user’s ID/name.
If it is successful, a message like "Password reset link sent" is displayed.
If there's an error (invalid email or server issue), an appropriate message is shown to the user.

#### Form Handling
The form collects the username and sends it when the user clicks "Send Reset Link."
Have to make input field is show, ensuring the user can’t submit an empty form.

#### Features:
This page communicates with the backend, which handles sending an actual username with the reset link.
Users can request a password reset link by providing their username.


Update in forget:


Utilizes useForm from react-hook-form to manage form submission and validation.
The form expects the user to enter their username for the password reset request.

Password Reset Logic:
On form submission (handleSubmit), the handlePasswordReset function is triggered.
It dispatches an action (requestPasswordReset) to request a password reset using the provided username.

Successful Response:
If the password reset request is successful, the response contains a reset URL.
A success message from the response is shown using window.alert.
The reset URL is copied to the user's clipboard using navigator.clipboard.writeText, and another alert confirms the copy operation.
Error Handling:

If the password reset fails, an error message is shown using alert.

Session Error:
Any errors related to the session (e.g., user not found) are captured via useSelector for global session state, though the actual error handling isn't fully detailed in this snippet.

Flow:
User enters their username and submits the form.
The system dispatches the password reset action.
On success, the reset link is copied to the clipboard, and a confirmation message is shown.
On failure, an error alert is shown.

Imports:
useForm: For form handling and validation.
useDispatch and useSelector: For interacting with Redux store.
window.alert: To show success or failure messages.

Expected Behavior of the code:
Success: Displays the reset message and copies the reset URL to clipboard.
Failure: Shows an error message when the reset request fails.


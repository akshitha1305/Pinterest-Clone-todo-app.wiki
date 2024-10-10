# Purpose
Allows users to reset their password by sending a reset link to their username

## Key Code:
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

#### Key Features:
This page communicates with the backend, which handles sending an actual username with the reset link.
Users can request a password reset link by providing their username.



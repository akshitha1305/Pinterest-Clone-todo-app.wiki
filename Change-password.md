# Purpose:
it provides functionality for users to change their password. This page can be accessed after logging in or via a password reset link. Users are required to enter their current password, new password, and confirmation of the new password.

## Key code:

import React, { useState } from 'react';

const ChangePass = () => {
  const [currentPassword, setCurrentPassword] = useState('');
  const [newPassword, setNewPassword] = useState('');
  const [confirmPassword, setConfirmPassword] = useState('');
  const [message, setMessage] = useState('');

  const handleChangePassword = async (event) => {
    event.preventDefault();
    
    if (newPassword !== confirmPassword) {
      setMessage('New passwords do not match.');
      return;
    }
    
    try {
      const response = await fetch('/api/change-password', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ currentPassword, newPassword }),
      });
      const data = await response.json();
      
      if (data.success) {
        setMessage('Password changed successfully.');
      } else {
        setMessage('Error: Current password is incorrect.');
      }
    } catch (error) {
      setMessage('Server error. Please try again later.');
    }
  };

  return (
    <div>
      <h2>Change Password</h2>
      <form onSubmit={handleChangePassword}>
        <label>
          Current Password:
          <input 
            type="password" 
            value={currentPassword} 
            onChange={(e) => setCurrentPassword(e.target.value)} 
            required
          />
        </label>
        <label>
          New Password:
          <input 
            type="password" 
            value={newPassword} 
            onChange={(e) => setNewPassword(e.target.value)} 
            required
          />
        </label>
        <label>
          Confirm New Password:
          <input 
            type="password" 
            value={confirmPassword} 
            onChange={(e) => setConfirmPassword(e.target.value)} 
            required
          />
        </label>
        <button type="submit">Change Password</button>
      </form>
      {message && <p>{message}</p>}
    </div>
  );
};

export default ChangePass;


### Details:

currentPassword: Holds the user’s current password input.
newPassword: Stores the user’s new password input.
confirmPassword: Stores the confirmation of the new password.
message: Displays feedback messages to the user, whether successful or if there’s an error.

#handleChangePassword:

Form submission prevents the default action with event.preventDefault().
Validates that newPassword and confirmPassword match. If they don’t, the function exits early and shows an error message.
Sends a POST request to /api/change-password with the current and new password. The backend verifies the current password and updates the user's password if it's correct.
On a successful password change, the user is shown a success message. If the current password is incorrect, an error message is displayed.

#### Key Features
Validates that the new passwords match before allowing submission.
Communicates with the backend to verify the current password and update the new password.
Provides feedback on successful password change or displays an error if the current password is incorrect or if passwords don’t match.
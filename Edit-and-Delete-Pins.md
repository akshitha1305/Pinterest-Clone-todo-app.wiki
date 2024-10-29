# Edit and Delete Pins
## Objective: Enable users to modify or remove their own pins on the platform.
### Acceptance Criteria:
* Users can only edit or delete their own pins.
* Editing should update the pin details in real-time.
* Deletion requires user confirmation to prevent accidental removals.
## API Endpoints for Edit and Delete Pins
### Edit Pin
* Method: PUT
* URL: /api/pins/:pinId/edit
* Request Body:
{
  "title": "Updated Title",
  "description": "Updated Description",
  "image_url": "Updated URL"
}
* Response: Success or error message with updated pin details.
* Permissions: Only the pin owner can edit.
### Delete Pin
* Method: DELETE
* URL: /api/pins/:pinId
* Request Body: None
* Response: Success message if deletion is confirmed.
* Permissions: Only the pin owner can delete.
### Design and Develop the Edit Pin Form
Form Fields:
* Title: Editable field for the pin’s title.
* Description: Editable field for additional details.
* Image URL: Field for updating the image link (if relevant).
UI/UX Design:
* Save Button: Allows users to save changes, visible only to the pin owner.
* Cancel Button: Discards any changes and closes the form.
* Validation: Ensure that the fields are not empty before submission.
### Develop the Delete Pin Button with Confirmation Dialog
* Delete Button: Place a delete button in the pin detail view, visible only to the pin owner.
Confirmation Dialog:
* Message: "Are you sure you want to delete this pin? This action cannot be undone."
* Options: Confirm and Cancel buttons for user decision.
* Post-confirmation Action: Trigger the delete API endpoint if the user confirms.
### Integrate API Calls for Edit and Delete Actions
Edit Action:
* Make a PUT request to the edit endpoint with the updated pin details.
* On success, update the UI to reflect the changes immediately.
* Display error messages if editing fails.
Delete Action:
* Trigger the confirmation dialog when the delete button is clicked.
* On confirmation, make a DELETE request to the delete endpoint.
* If successful, remove the pin from the UI; otherwise, show an error.
### Validation for Editing
* Ownership Check: Add validation to ensure only the pin creator (owner) can access and submit the edit form or delete the pin.
* Error Handling: If a non-owner attempts to edit or delete a pin, return a "403 Forbidden" error.
### Review and Check-in
* Test the API endpoints independently with valid and invalid requests.
* Test the Edit Pin form for proper input handling, validation, and submission.
* Test the Delete action to ensure the confirmation dialog and deletion flow work as expected.


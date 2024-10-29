# Create Pin with image url and description
The purpose of this user story is to enable users to create and share visually engaging pins with images and descriptions, enhancing user engagement and content creation on the platform. This feature fosters a vibrant, interactive community and enriches the overall user experience.
* Allow users to create and share pins with an image and a description.
* Validate the data before submitting to ensure quality and consistency.
* Save pin data to the backend database, including the uploaded image.

## Pin Upload API
## Objective: Create an endpoint to process pin creation requests and handle image uploads.
###  API Endpoint: /api/pins/create
### HTTP Method: POST
###  Request Body:
   *  image: Image file (required, max size 5 MB, allowed formats: jpg, png).
   *  description: String (required, max length 300 characters).
 ## Response:
  ###  Success: { status: "success", message: "Pin created successfully" }
   ### Error: { status: "error", message: "Error details here" }
## Pin Form UI
## Objective: Provide a visually appealing and user-friendly form layout for pin creation.
 ### UI Components:
  * Image Upload Field: Drag-and-drop area or upload button for images.
  * Description Field: Text area for user input.
  * Create Pin Button: Submits the form.
###  Design Considerations:
  * Responsive design to work on both desktop and mobile.
  * Clear labeling of each input field.
  * Instructions for image upload (e.g., supported file formats, max size).
## Set Up Client-Side Validation for Form Inputs
## Objective: Ensure all inputs meet validation criteria before sending them to the backend.
 ### Validation Requirements:
  * Image: Check for non-empty field, valid file format, and size under 5 MB.
  * Description: Ensure non-empty field and limit to 300 characters.
 ###  Error Handling: Display user-friendly error messages for each validation issue (e.g., “Please upload an image” or “Description too                  long”).
 ### Tooling: Utilize client-side JavaScript validation with libraries if necessary.
## Form  Submission Integration
## Objective: Implement logic to submit the form data to the backend API upon successful validation.
 ### Actions:
  * Attach an event listener to the form’s submit button.
  * On form submit, validate the data and send a POST request to /api/pins/create with the image and description.
  * Display a success or error message based on the response from the backend.
 ### Error Handling:
  * Display a general error message if the submission fails (e.g., network error, server issue).
  * Provide retry options if necessary.
## Review and Check-In
 ## Objective: Review code quality, ensure all tasks meet acceptance criteria, and prepare for deployment.
 ### Actions:
  * Test the pin creation form on different devices and screen sizes.
  * Ensure all components integrate smoothly with the backend.




![image](https://github.com/user-attachments/assets/cd41110f-aee2-4e23-86ed-fdf021bcb827)



* This interface provides users with a straightforward way to add new pins to their collection by entering relevant details in the form.






![image](https://github.com/user-attachments/assets/503c0d68-2835-4b3c-a346-8b377bc2bad0)
* This image shows a "Create Pin" page where user has filled in the fields with a title ("cat image") and an image URL, and they can   
  submit this information by clicking the red "Create Pin" button. 
* This interface allows users to add new pins to their boards

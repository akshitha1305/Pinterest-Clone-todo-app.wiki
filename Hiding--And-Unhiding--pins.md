#  Overview
This feature allows users to hide specific pins they do not wish to see in their feed. This is a user-driven option designed to enhance the feed's relevance by filtering out unwanted content. An "Unhide" option is also available to allow users to restore previously hidden pins.
## Design and Implementation
### Designing the "Hide" Option
Created a "Hide" button option for each pin, accessible through an icon on the pin’s UI. The button was positioned intuitively for easy access.
###  Frontend Implementation of "Hide" Button
* Developed the frontend UI to include the "Hide" button on each pin. The button was made clickable, with animations and visual feedback     indicating when a pin has been hidden.
* Added subtle visual effects to the button to provide immediate user feedback upon selection.
### Backend Logic for Hidden Pins
* Defined backend logic to store hidden pins for each user, updating the user’s profile to mark specific pins as hidden.
* Adjusted the database schema to support a hidden pins attribute, linking each hidden pin specifically to the user who hid it. 
![image](https://github.com/user-attachments/assets/e9c6d49a-10be-4f86-8f7a-cbd0ef47efb6)

![image](https://github.com/user-attachments/assets/e2caad8e-0da8-4d7d-aa00-043f542d4c77)

###  Modifying Feed Display Logic
* Updated the feed display algorithm to exclude pins marked as hidden by the user. This ensures the hidden content does not reappear in   their feed unless unhidden.
* Implemented efficient data filtering to keep the feed response time optimized while checking for hidden pins.
### Testing of the "Hide" Feature
* Conducted comprehensive testing to verify that hidden pins do not appear in the user’s feed across sessions and devices.
* Implemented unit tests to confirm that the hidden status is accurately recorded and retrieved from the database.
### Implementing the "Unhide" Functionality
* Designed an "Unhide" option, accessible through the user's settings or a designated section for hidden pins.
* Built backend support to update the pin's status when unhidden, reintroducing it to the user's feed immediately.
![image](https://github.com/user-attachments/assets/d8d14a0e-c998-45b2-a0a8-5f22daeb889c)

![image](https://github.com/user-attachments/assets/39f6f7ac-501b-4838-a497-7d47d3d05b47)

### Review and Code Check-In
* Completed a thorough code review to ensure adherence to project standards.
* Created a comprehensive outline of the feature, specifying backend routes, database schema changes, and the user flow. This overview   ensures clarity on the functionality and integration of the "Hide Pins" feature for seamless future reference
* After thoroughly testing and confirming that all acceptance criteria were met, I proceeded to merge the feature into the main branch.     This step ensured that the new functionality was integrated smoothly into the project without disrupting existing features


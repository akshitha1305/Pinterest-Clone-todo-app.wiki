# Priority Selector Styling

The .priority-select class styles the dropdown menu where users select the priority level for tasks. Here’s what each style does:

margin-bottom: 10px; - Adds space below the selector to separate it from other elements.
padding: 8px; - Adds space inside the dropdown for comfortable clicking and readability.
border-radius: 5px; - Gives the selector rounded corners for a smoother appearance.
border: 1px solid #ddd; - Adds a light gray border around the dropdown for a subtle outline.
font-size: 16px; - Sets the font size for better readability.
width: 100%; - Ensures the dropdown stretches to the full width of its container for a uniform look.

## Light and Dark Theme Toggle Styling

Styling with a Light and Dark Theme Switch
When the "dark-mode" class is applied to the body, styles for switching between light and dark modes are included in this section.

Text and Background Colors in Dark Mode:

background-color: #1a1a1a; - For a dark theme, this sets the page's background color to a dark gray.
color: #f1f1f1; - Selects a light tone for the text to contrast and make it easier to read against the dark backdrop.
Dark Mode Background Image for.bg-container:

Background image: In dark mode, this applies a simple black-themed background to the.bg-container.
Properties of the background:
background-size: cover; - - Makes sure the picture fills the container completely without extending.
The picture is centered inside the container by using background-position: center;.
background-repeat: no-repeat; - Stops the repetitive picture.
Dark Mode Container Background and Border:

Container-fluid dark mode settings:

rgba(42, 42, 42, 0.8); background-color; - Produces a dark, semi-transparent backdrop to visually differentiate this area.
border: 1px solid #444; - To improve distinction from the rest of the content, a darker border is added.
Containers for Doraemon and Kookie that float
The Doraemon and Kookie floating quotation boxes on the page are positioned and laid out according to the.doraemon-container and.kookie-container classes.

position: fixed; - Ensures that the containers at the bottom of the screen remain visible even while scrolling by fixing them there.
top: 20px; - Places the containers 20px above the screen's bottom.
flex-direction: column;
display: flex; 
align-items: center; - Centers the text and picture content in each container both horizontally and vertically.
z-index: 1000; - Ensures that the containers stay above the majority of other items.


Positioning on Screen:

.doraemon-container: Located around 20 pixels to the right.
.kookie-container: Left: 20px; is the location on the left.
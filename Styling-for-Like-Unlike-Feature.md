# Intro
###  This guide explains the custom styling used for quote boxes and the "Tip of the Day" container. The goal is to create a design that feels friendly and clear, helping users easily interact with comments by liking or unliking them, with instant visual feedback.
## Quote Box Styling
### `.doraemon-quote, .kookie-quote {
  background-color: rgba(255, 255, 255, 0.9); /* Light, slightly transparent background */
  color: #333; /* Dark gray text color for readability */
  padding: 10px 15px; /* Adds space inside the box for a cleaner look */
  border-radius: 8px; /* Rounded corners for a softer appearance */
  box-shadow: 0px 4px 12px rgba(0, 0, 0, 0.2); /* Subtle shadow for depth */
  font-size: 14px; /* Sets font size */
  text-align: center; /* Centers the text */
  margin-bottom: 5px; /* Adds space below each box */
  max-width: 200px; /* Limits the box width */
  line-height: 1.4; /* Adjusts line spacing */
  font-weight: bold; /* Makes text bold for emphasis */
}
`
## This helps make each quote box visually distinct and easy to recognize when a user likes or unlikes a comment.
## The .tip-container class styles a small notification box that sits in the top-right corner of the screen, perfect for providing quick tips or guidance.
`.tip-container {
  position: fixed; /* Keeps the container in the top-right corner */
  top: 20px;
  right: 20px;
  display: flex;
  flex-direction: column;
  align-items: center; /* Centers the content within the box */
  z-index: 1000; /* Ensures the container is on top of other elements */
  background-color: rgba(255, 255, 255, 0.9); /* Light, semi-transparent background */
  padding: 10px 15px; /* Adds space for readability */
  border-radius: 8px; /* Rounded corners for a friendly look */
  box-shadow: 0px 4px 12px rgba(0, 0, 0, 0.2); /* Shadow for depth */
  max-width: 200px; /* Limits the container width */
}
`
## The .tip-text class styles the text inside the tip container.
`.tip-text {
  font-size: 14px; /* Sets text size */
  color: #333; /* Dark gray color for readability */
  font-weight: bold; /* Makes text bold for emphasis */
  margin-bottom: 5px; /* Adds space below the text */
  text-align: center; /* Centers the text */
}
`

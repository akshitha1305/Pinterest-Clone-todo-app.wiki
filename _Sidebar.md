# To-Do App :

## Overview

This To-Do App allows users to efficiently manage their tasks. Users can add, edit, delete, and save tasks, with task persistence across sessions through local storage. Additionally, the app provides alerts for invalid inputs and ensures task descriptions display fully.

### Features

**Add Task**: Allows users to add tasks by entering descriptions and clicking the "Add" button.

**View Tasks**: Displays all tasks in the order they were added.

**Edit Task**: Enables users to update a task's description.

**Delete Task**: Removes tasks that are no longer needed.

**Local Storage Persistence**: Saves tasks locally, ensuring they reload after refreshing or reopening the app.

**Error Handling for Blank Input**: Alerts the user if an attempt is made to add an empty task description.

**Full Task Display**: Ensures task descriptions are displayed without truncation.

# User Guide

**Adding a Task:**

Enter the task description in the input field.

Click the "Add" button.

The task will appear in the task list below the input field.

**Viewing Tasks:**

All tasks are displayed in the order they were added. The list updates as you add, edit, or delete tasks.

**Editing a Task:**

Click the edit icon (✏️) next to a task to modify its description.

After editing, press "Enter" or click outside the input field to save the changes.

**Deleting a Task:**

Click the delete icon (🗑️) next to a task to remove it.

**Local Storage and Reloading:**

Tasks are saved locally on your device. Refreshing or reopening the app will automatically reload the saved tasks.

**Handling Blank Task Descriptions:**

If you attempt to add a blank task description, an alert message will appear, prompting you to enter valid text.

## Error Handling

**Blank Input Alert:**

If a blank task description is entered, the app displays an alert message: "Please enter a task description."

**Local Storage Errors:**

If there are issues with saving or loading tasks from local storage, the app will notify the user and suggest troubleshooting steps.

# "Share Profile" Feature :

## Overview

This feature enables users to share their profile directly through popular social media platforms. It includes the design and implementation of a "Share Profile" button on the profile page, integrating with social media APIs, and ensuring a seamless, secure, and privacy-compliant sharing experience across devices and browsers.

### Key Features

**"Share Profile" Button:** Adds a dedicated button for profile sharing with customizable social media platform options.

**UI Implementation:** Provides a user-friendly frontend UI with visually distinct social media icons.

**API Integration:** Enables direct sharing of profile links through supported social media APIs.

**Cross-Platform Testing:** Ensures functionality and responsiveness across multiple devices, browsers, and social media platforms.

**Privacy and Security Compliance:** Implements secure and compliant handling of profile links.

### User Guide

**Accessing the "Share Profile" Button:**

Navigate to the profile page.

Locate the "Share Profile" button near the top of the profile page.

**Selecting a Social Media Platform:**

Click on the "Share Profile" button to view a dropdown or pop-up menu with social media options (e.g., Facebook, Twitter, LinkedIn).

Choose a platform to share the profile.

**Direct Sharing:**

Once a platform is selected, the app will redirect to the respective social media site, where users can finalize and post the shared profile link.

### Technical Implementation

**Frontend UI**

**Button Design and Styling:**

Use custom styling in styles.css or your CSS framework to make the button visually engaging and accessible.

**Icon Integration:**

Add platform icons (e.g., Facebook, Twitter, LinkedIn) using SVG or icon libraries such as Font Awesome for quick identification.

### Testing Guidelines

**Cross-Browser Testing:** Confirm that the "Share Profile" button and links work on Chrome, Firefox, Safari, and Edge.

**Device Testing:** Test on both mobile and desktop devices to ensure responsiveness.

**Platform Validation:** Verify that the shared link opens correctly on each social media platform.

**Privacy Check:** Confirm that shared links do not expose unintended personal information.



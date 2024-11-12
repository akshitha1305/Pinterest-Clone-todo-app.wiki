# User Story:
As a user, I want to manage tasks by marking them as complete, editing, or deleting them, so I can keep my task list organized and up-to-date.
# Functional Requirements:
## 1.Task Completion Toggle:
* Enable users to mark a task as complete by checking the checkbox next to it.
* Unmark a completed task to revert it to an active state.
![image](https://github.com/user-attachments/assets/44b2425f-711b-4f6e-95f2-2f4946417731)

## 2.Visual Differentiation:
* Apply a distinct style (e.g., strikethrough text) to visually differentiate completed tasks.
* Ensure this style is consistent across all views.
![image](https://github.com/user-attachments/assets/98a33b30-8cf6-49ad-8064-86213d6dfc73)

## 3.Persistence of Completion Status:
* Retain the completion status of each task even after the app is refreshed or reopened.
* Use a database field (e.g., isCompleted) to store the completion state of each task.
![image](https://github.com/user-attachments/assets/05d7d3d3-6f50-4e76-af05-8f30d4aca486)

## 5.Task Priority Retention:
* Confirm that each completed task retains its priority label alongside its checked status for clarity.

## 6.Editing a Task:
* Allow users to edit both active and completed tasks by selecting an "Edit" option.
* Present a form or inline text field for users to modify the task content.
* Ensure the updated content is saved and displayed immediately after editing.
![image](https://github.com/user-attachments/assets/6baaa71a-6126-4400-a64b-5f8fd2c2df66)

## 7.Deleting a Task:
* Provide users with an option to delete a task, regardless of its completion status.
* Prompt users to confirm deletion to prevent accidental removals.
* Permanently remove the task from the list and database once confirmed.
![image](https://github.com/user-attachments/assets/24d8e579-9835-4650-bc7d-2708d1f9e554)


## Implementation Steps:
### 1.Frontend UI:
* * Add a checkbox next to each task item for completion.
* * Use CSS to apply strikethrough text or other visual styles to tasks marked as complete.
* * Include "Edit" and "Delete" icons or buttons next to each task for easy access.
### 2.Backend Logic:
* Update the task model to include an isCompleted boolean field.
* Modify API endpoints to handle:
* Updating a task’s completion status.
* Editing a task’s content.
* Deleting a task from the database.
### 3.Data Persistence:
* Store the completion status in the database to ensure each task's state persists across sessions.
* Save edited content in the database for immediate retrieval.
* Remove deleted tasks from the database permanently.
### 4.View Organization:
* Implement a sorting function to group completed and active tasks.
* Use different sections or highlights to differentiate completed tasks in the UI.
### Testing:
* Test the completion toggle functionality to verify tasks can be marked/unmarked as complete.
* Verify that edited tasks display the new content immediately.
* Confirm that deleted tasks are removed permanently and no longer appear in the list.
* Ensure UI displays priority labels for completed tasks.
* Test completed tasks for editing and deletion functionality.
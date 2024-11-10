# 1. Delete Pin Comment (handleDeleteComment)
This function deletes a comment after confirming with the user.

Confirmation:

Asks the user to confirm before deleting by showing a popup message.
If the user selects "No," the delete action is canceled.
Delete Process:

Calls the **deleteComment** API to delete the comment.
Removes the deleted comment from the comments state using the comment ID.
Displays a success message upon deletion.
Closes any open dialog associated with the comment after deletion.

* Error Handling:
Logs an error message to the console if the delete fails.


## 2. Like/Unlike Pin Comment (handleLikeComment)
This function toggles the like status of a comment.

Like Process:

Calls the likeComment API to like or unlike the comment.
Updates the comments state with the returned updated comment data.
Uses map() to generate a new array, replacing only the liked/unliked comment.

* Error Handling: Logs an error message to the console if the like action fails.
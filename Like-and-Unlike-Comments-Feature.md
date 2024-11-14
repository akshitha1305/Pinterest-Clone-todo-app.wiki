# Overview
## This documentation provides a simple overview of the code and actions involved in allowing users to like and unlike comments. The goal of this feature is to enable users to interact with comments seamlessly, with a smooth user experience.
# Action Types
## The following action types are relevant to the "like and unlike comments" feature:

* LIKE_COMMENT: Triggered when a user likes a comment.
* DELETE_COMMENT: Allows a user to delete a comment if needed.
# Actions:
### likeComment- allows a user to "like" a comment. It calls the likeComment function from the userService and then dispatches the updated comment to the store.
`export const likeComment = (commentId, userId) => async (dispatch) => {
  try {
    const updatedComment = await userService.likeComment(commentId, userId);
    dispatch({
      type: LIKE_COMMENT,
      comment: updatedComment, // Updated comment data
    });
  } catch (error) {
    console.error("Error liking comment:", error);
  }
};
`

## Parameters:
* commentId: The ID of the comment to be liked.
* userId: The ID of the user liking the comment.

## Description:
### The function calls userService.likeComment, which updates the backend with the "like" action for the comment.
# Service Functions
## In the above example, userService functions such as likeComment handle interactions with the backend. They are responsible for updating the database and ensuring that "likes" are stored correctly.
## Example Usage
When a user clicks on the "like" button for a comment:

1. Dispatch Action: The likeComment function dispatches the LIKE_COMMENT action.
2. Update Store: Redux store is updated with the new "liked" status of the comment.
3. Visual Feedback: The UI updates to reflect that the comment is now "liked."
For unliking, the process is reversed, using a hypothetical unlikeComment action.
# 1. Follow/Unfollow Other Users
## API Endpoint for Follow/Unfollow Actions
* **Endpoint**: POST /api/users/:userId/follow
* **Purpose**: This endpoint enables users to follow or unfollow other users.
* **Request** **Parameters**:
   * **userId** (Path parameter): The ID of the user performing the follow/unfollow action.
* **Request** **Body**:

`{
  "targetUserId": "string" // The ID of the user being followed/unfollowed
}
`
* **Response**:
   * **Success (200):** Returns a JSON object indicating the updated follow status

```{
  "status": "success",

  "message": "You are now following/unfollowing [targetUserId]",

  "following": true // or false based on action taken
}
```

* **Error (400):** Returns an error message if the follow/unfollow request fails (e.g., invalid user ID, user does not exist).

```
{
  "status": "error",
  "message": "Unable to follow/unfollow user."
}

```

## Database Schema for Follow Relationships
* Collections:

* Users Collection:
   Stores the basic user details, with additional fields to manage follow data.
* Fields:
 > `followers`: Array containing IDs of users who follow the current user.

>  `following`: Array containing IDs of users whom the current user follows.

## Frontend - Follow/Unfollow Button Component
* Component Name: FollowButton.js
* Purpose: Renders a dynamic button that toggles between Follow and Unfollow based on the current follow status.
* Implementation:
* State Management: Uses React useState hook to manage the follow state (e.g., isFollowing).
* Event Handling: On button click, the component calls the follow/unfollow API. Updates the button text and style based on the API response (Follow if not following, Unfollow if following).

## Integration of Button with API
### API Call: Triggers an API call on button click.
* **Request**: Sends the user ID and targetUserId to the backend API.
* **Response Handling**:
* **Success**: Updates the local state (isFollowing) to toggle the button text.
* **Error Handling**: Displays an error message on failure.

### UI State Update Based on API Response
* **Loading State**: Adds a loading spinner or disables the button while the API call is processing.
*** Error Handling**: Displays an error alert if there is an issue with the follow/unfollow action.

# View Followers and Following List
## API Endpoints to Fetch Followers and Following List
* **Followers Endpoint**: GET /api/users/:userId/followers

* **Following Endpoint**: GET /api/users/:userId/following

* **Purpose**: Allows users to view a list of people they are following and their own followers.

* **Request Parameters**:

* **userId (Path parameter)**: The ID of the user whose followers or following list is requested.

* Response:

> **Success (200):** Returns a paginated list of user details for followers or following

```
{
  "status": "success",
  "data": {
    "users": [
      {
        "userId": "string",
        "username": "string",
        "profileImage": "string"
      },
      // additional user objects
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 10
    }
  }
}
```

**Error (400)**: Returns an error message if the user ID is invalid or data retrieval fails.

## Frontend - Followers/Following List Display
* **Components**: FollowersList.js and FollowingList.js
* **Purpose**: These components display the followers and following lists for the user.
**### Implementation**
* **UI Elements**:Each list item shows the user’s profile image, name, and a quick follow/unfollow button.
* **API Integration**: Fetches data from the API when the component mounts.
* **Pagination Support**: Supports pagination or infinite scrolling to load additional data as the user scrolls

**Follow Button to follow the user**
![follow](https://github.com/user-attachments/assets/821a1330-e629-4ea8-bdd7-a0322906d126)

**Unfollow Button to unfollow user**
![unfollow](https://github.com/user-attachments/assets/fba34984-7a91-4f6a-b560-0dccafa00d1e)

**Number of followers and following displayed on profile page**
![profile](https://github.com/user-attachments/assets/b37ec2b5-92b9-47fb-94d0-997e6a19c117)

**User can see his followers**
![foolowers](https://github.com/user-attachments/assets/21b7f17d-99ff-4f85-98d2-d63d3d4987e7)

**User can see his following**
![foloing](https://github.com/user-attachments/assets/7afa2404-8ccc-4121-8703-517e2ad7db58)




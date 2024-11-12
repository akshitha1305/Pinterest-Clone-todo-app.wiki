# Feature Details
## 1.Search Bar for Discovering Users
* The search bar lets users discover others based on interests, profile details, or specific keywords.
* Users can type a name or keyword to initiate a search and retrieve matching profiles.
## 2.Displaying Search Results
* A list of profiles matching the search query is displayed with:
* Profile Picture: A visual reference for user identification.
* Name: The display name of the user.
## 3.Viewing User Profiles from Search Results
* Users can click on profiles in the search results to view more details about that user.
## 4.Follow and Unfollow Actions
* Users have a "Follow" button in the search results next to each profile, allowing them to follow directly.
* If a user is already following someone, the button changes to "Unfollow," enabling unfollowing directly from the search results.

# Code Implementation Overview
### Frontend - Search Page (client/src/pages/Search.js)

The Search.js file likely contains the main logic for handling user searches.
The component should:
* Render a search bar for entering keywords or names.
* Display matching profiles as a list of results.
* Include follow/unfollow buttons in each result item.

Code Example:

```

// Example: Search.js - Render Follow/Unfollow Button
const handleFollowToggle = (userId) => {
    // Dispatch action to follow/unfollow user
    dispatch(toggleFollow(userId));
};

return (
    <div>
        <input type="text" onChange={(e) => setSearchQuery(e.target.value)} placeholder="Search users..." />
        {searchResults.map((user) => (
            <div key={user.id}>
                <img src={user.profilePicture} alt={`${user.name}'s profile`} />
                <p>{user.name}</p>
                <button onClick={() => handleFollowToggle(user.id)}>
                    {user.isFollowing ? "Unfollow" : "Follow"}
                </button>
            </div>
        ))}
    </div>
);

```
### Backend - User Controller (server/controllers/users.js)

The users.js controller handles backend logic for user-related actions.
This controller should include functions to:
* Fetch users based on the search query.
* Handle follow/unfollow requests from the client

Code Example:

```

// Example: Follow/Unfollow User
const toggleFollow = async (req, res) => {
    const { userId, followId } = req.body; // userId: user performing the action, followId: target user
    try {
        const user = await User.findById(userId);
        if (user.following.includes(followId)) {
            user.following.pull(followId); // Unfollow
        } else {
            user.following.push(followId); // Follow
        }
        await user.save();
        res.status(200).json({ message: "Follow status updated successfully." });
    } catch (error) {
        res.status(500).json({ error: "An error occurred while updating follow status." });
    }
};

```

### Database Model - User Model (server/models/user.js)

The user.js model should define the user schema with an array field following that stores the IDs of followed users.

```

const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
    name: String,
    profilePicture: String,
    following: [{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }] // Array of user IDs
});

module.exports = mongoose.model('User', userSchema);

```

## Steps to Use the Feature
1. Initiate a Search
* Enter the desired name or keyword in the search bar and press enter.

![image](https://github.com/user-attachments/assets/7e247066-6987-4326-b1b1-eafd79d0632b)

2. View Search Results
* A list of users matching the search query will appear, each with a profile picture, name, and a follow/unfollow button.

![image](https://github.com/user-attachments/assets/b3770953-d051-46dc-adc9-1b4fcc75e873)

3.Follow or Unfollow Users
* To follow a user, click the "Follow" button next to their profile in the search results.
* If already following, click the "Unfollow" button to remove them from your following list directly from the search results.

![image](https://github.com/user-attachments/assets/f60ac6f2-b410-41bc-a85b-b504ec445c22)

![image](https://github.com/user-attachments/assets/ed2a92a4-2d06-49aa-9c0d-40443e95a9f9)




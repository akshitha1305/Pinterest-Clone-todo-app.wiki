## # Purpose:
Displays user profile information and pins created by the logged-in user.

Key code:
useEffect(() => {
  // Fetch the user's profile data when the component loads
  fetchUserProfile();
}, []);

const fetchUserProfile = async () => {
  const response = await fetch(`/api/users/${userId}`);
  const userData = await response.json();
  setUser(userData);
};

Functionalities:

>fetchUserProfile() fetches the user's profile data.
>The username and name profile picture is displayed.
>A list of pins created by the user is also shown, retrieved from the backend

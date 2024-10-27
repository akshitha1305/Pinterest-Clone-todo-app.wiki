# Like\Unlike

**API Functions Documentation**
_likePin_
Likes a pin for a specific user.

Code Parameters:

userId (String): The ID of the user.
photoUrl (String): The URL of the photo to be liked.
Usage:

Code:90z

await likePin({ userId: 'user123', photoUrl: 'https://Unsplash## ## .com/photo.jpg' });
Endpoint:

Method: PUT
URL: /{userId}/like-pin
Payload: { photoUrl: String }
unlikePin
Unlikes a pin for a specific user.

Parameters:

userId (String): The ID of the user.
photoUrl (String): The URL of the photo to be unliked.
Usage:

Code:
await unlikePin({ userId: 'user123', photoUrl: 'https://Unsplash.com/photo.jpg' });
Endpoint:

Method: PUT
URL: /{userId}/unlike-pin
Payload: { photoUrl: String }
deleteSavedPin
Deletes a saved pin for a specific user.

Parameters:

userId (String): The ID of the user.
photoUrl (String): The URL of the photo to be deleted.
Usage:

COde: 

await deleteSavedPin({ userId: 'user123', photoUrl: 'https://Unsplash.com/photo.jpg' });
Endpoint:

Method: PUT
URL: /{userId}/delete-pin
Payload: { photoUrl: String }
createPin
Creates a custom pin for a specific user.

Code Parameters:

userId (String): The ID of the user.
title (String): The title of the pin.
imageUrl (String): The URL of the image to be used for the pin.
Usage:

Code: 
await createPin({ userId: 'user123', title: 'My New Pin', imageUrl: 'https://Unsplash.com/image.jpg' });
Endpoint:

Method: POST
URL: /{user_id}/create-pin
Payload: { title: String, imageUrl: String }
getRandomPins
Fetches random pins.

Parameters:

None
Usage:

javascript

const pins = await getRandomPins();
Endpoint:

Method: GET
URL: /get/random-pins

So, below is the code for users to attach.

export const likePin = async ({ userId, photoUrl }) => {
  return await instance.put(`/${userId}/like-pin`, { photoUrl });
};

export const unlikePin = async ({ userId, photoUrl }) => {
  return await instance.put(`/${userId}/unlike-pin`, { photoUrl });
};

export const deleteSavedPin = async ({ userId, photoUrl }) => {
  return await instance.put(`/${userId}/delete-pin`, { photoUrl });
};

// Add a new API call for creating a custom pin
export const createPin = async ({ userId, title, imageUrl }) => {
  const user_id = localStorage.getItem('userId');
  return await instance.post(`/${user_id}/create-pin`, {
    title,
    imageUrl
  });
};

export const getRandomPins = async () => {
  return await instance.get("/get/random-pins"); // Assuming you have an endpoint like /api/random-pins
};
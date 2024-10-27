# Controllers (Users)

**Backend API Endpoints Documentation:** 

PUT /:id/like-pin
Likes a pin for a specific user.

Request is:

id (String): The ID of the user.
Request Body:

photoUrl (String): The URL of the photo to be liked.
Response:

Returns the updated user object with the liked pin added to the likedPins array.

Error Response:

Status: 500 Internal Server Error
Body: { "error": "A database error has occurred" }

Code for Like property:

usersRouter.put(
  "/:id/like-pin",
  passport.authenticate("jwt", { session: false }),
  async (request, response) => {
    try {
      const user = await User.findByIdAndUpdate(
        request.params.id,
        { $addToSet: { likedPins: request.body.photoUrl } },
        { new: true }
      );
      return response.json(user);
    } catch (exception) {
      return response
        .status(500)
        .json({ error: "A database error has occurred" });
    }
  }
);


=================================================================

PUT /:id/unlike-pin
Unlikes a pin for a specific user.

Request is:

id (String): The ID of the user.
Request Body:

photoUrl (String): The URL of the photo to be unliked.
Response:

Returns the updated user object with the unliked pin removed from the likedPins array.

Error Response:

Status: 500 Internal Server Error
Body: { "error": "A database error has occurred" }

Code for Unlike property:

usersRouter.put(
  "/:id/unlike-pin",
  passport.authenticate("jwt", { session: false }),
  async (request, response) => {
    try {
      const user = await User.findByIdAndUpdate(
        request.params.id,
        { $pull: { likedPins: request.body.photoUrl } },
        { new: true }
      );
      return response.json(user);
    } catch (exception) {
      return response
        .status(500)
        .json({ error: "A database error has occurred" });
    }
  }
);

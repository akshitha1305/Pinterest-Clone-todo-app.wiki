# ProfileHeader Component

## ProfileHeader.js

This file is responsible for rendering the user’s profile header, displaying basic information such as the name, username, and avatar.

### Code Overview

``` react 

import React from "react";
import "./ProfileHeader.css";

const ProfileHeader = ({ user }) => {
  return (
    <div className="header__container">
      <div className="avatar__wrapper">
        <div className="avatar">{user.name.charAt(0).toUpperCase()}</div>
      </div>
      <h1>{user.name}</h1>
      <span className="username">Username: @{user.username}</span>
    </div>
  );
};

export default ProfileHeader;

```

## Functionality
* Avatar: Displays the first letter of the user’s name in uppercase inside a circle.
* User Name: The user's full name is displayed as a heading.
* Username: The user’s username is displayed as a label prefixed by an "@".


## ProfileHeader.css

This file contains the styles for the ProfileHeader component, ensuring a clean and responsive design.

### Key Styles

``` react 
.header__container {
    display: flex;
    flex-direction: column;
    margin-bottom: 48px;
    text-align: center;
}

.avatar__wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 12px 0;
}

.avatar {
    font-size: 40px;
    font-weight: 700;
    color: black;
    width: 120px;
    height: 120px;
    background-color: var(--lightgray);
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 50%;
    overflow: hidden;
}

.username {
    color: #111;
    margin: 4px 0;
}
```

## Styles Breakdown
* header__container: Centralizes the content and adds spacing below.
* avatar__wrapper: Ensures the avatar is centered and padded.
* avatar: Creates a circular container to display the user’s initials.
* username: Simple styling for the username with margin and text color.

## Reducers

### RootReducer.js
The rootReducer combines different reducers to manage the global state. It includes:

* sessionReducer: Manages user session data.
* sessionErrorReducer: Handles errors related to the session.
* pinReducer: Manages data related to pins (e.g., saved pins).


``` react 

import { combineReducers } from "redux";
import pinReducer from "./pinReducer";
import sessionReducer from "./sessionReducer";
import sessionErrorReducer from "./sessionErrorReducer";

const rootReducer = combineReducers({
  session: sessionReducer,
  sessionError: sessionErrorReducer,
  pin: pinReducer,
});

export default rootReducer;

```

## sessionReducer.js
This reducer manages the current user's session, keeping track of whether the user is authenticated and their details.

``` react 

import { SET_CURRENT_USER } from "../actions/session";

const INITIAL_STATE = {
  isAuthenticated: false,
  user: {},
};

const sessionReducer = (state = INITIAL_STATE, action) => {
  switch (action.type) {
    case SET_CURRENT_USER:
      return {
        isAuthenticated: !!Object.keys(action.user).length,
        user: action.user,
      };
    default:
      return state;
  }
};

export default sessionReducer;

```

*  SET_CURRENT_USER: Updates the state with the authenticated user's information.

## pinReducer.js
This reducer manages the pin feed and saved pins for the user.

``` react 
import {
  FETCH_SAVED_PINS,
  SET_FEED,
  SAVE_PIN,
  DELETE_SAVED_PIN,
  CREATE_CUSTOM_PIN,
} from "../actions/pin";

const INITIAL_STATE = {
  feed: [],
  saved: [],
};

const pinReducer = (state = INITIAL_STATE, action) => {
  switch (action.type) {
    case FETCH_SAVED_PINS:
      return {
        ...state,
        saved: action.photoUrls,
      };
    case SET_FEED:
      return {
        ...state,
        feed: action.photoUrls,
      };
    case SAVE_PIN:
      return {
        ...state,
        saved: [...state.saved, action.photoUrl],
      };
    case DELETE_SAVED_PIN:
      return {
        ...state,
        saved: state.saved.filter((url) => url !== action.photoUrl),
      };
    case CREATE_CUSTOM_PIN:
      return {
        ...state,
        feed: [action.pin, ...state.feed],
        saved: [...state.saved, action.pin.photoUrl],
      };
    default:
      return state;
  }
};

export default pinReducer;
```

* FETCH_SAVED_PINS: Retrieves saved pins.
* SET_FEED: Sets the feed for the user.
* SAVE_PIN: Adds a pin to the saved list.
* DELETE_SAVED_PIN: Removes a pin from the saved list.
* CREATE_CUSTOM_PIN: Adds a custom pin to the feed.




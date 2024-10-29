# **API Endpoints:**

## Save Pin Endpoint:

* **Endpoint**: POST /api/pins/save

* **Description:** Allows authenticated users to save pins.

### Request Parameters:

* **pin_id (string):** Unique identifier for the pin.

* **user_id (string):** Unique identifier for the user.

### Response:

* **Success:** { "status": "success", "message": "Pin saved successfully" }

* **Failure:** { "status": "error", "message": "Failed to save pin" }

![savepin_ss 1](https://github.com/user-attachments/assets/27f2b708-a4f5-468e-911e-8b6c7484317f)


##  Download Pin Endpoint:

* **Endpoint:** GET /api/pins/download

* **Description:** Generates a URL for authenticated users to download a pin.

### Request Parameters:

* **pin_id (string):** Unique identifier for the pin.

### Response:

* **Success:** { "status": "success", "download_url": "<generated-url>" }

* **Failure:** { "status": "error", "message": "Failed to generate download URL" }

![download_pin 1](https://github.com/user-attachments/assets/2f5a5b32-cb6c-42a4-8d31-a14fee11ab1a)

# Database Schema:

## Pins Table:

### Stores all saved pins, including:

* **pin_id (Primary Key):** Unique ID for each pin.

* **user_id (Foreign Key):** ID of the user saving the pin.

* **url:** URL of the pin image.

* **created_at:** Timestamp of pin creation.

## Users Table

Stores user information and access levels.

## Downloads Table

### **Tracks pin downloads for permission validation, including:**

* **download_id (Primary Key):** Unique download ID.

* **pin_id (Foreign Key):** ID of the downloaded pin.

* **user_id (Foreign Key):** ID of the user downloading the pin.

* **download_url:** Temporary or signed URL for download.

![savepin33 1](https://github.com/user-attachments/assets/37312f0b-bdbb-4857-9141-e8cf3181428d)

## Frontend Development:

### Save Pin UI

* **Button:** "Save" button for each pin.

* **User Feedback:** Shows success/failure message on pin save.

* **State Management:** Updates saved status in the app state.

### Download Pin UI

* **Button:** "Download" button for each pin.

* **User Feedback:** Displays progress and success/failure messages.

* **State Management:** Verifies if user has download permissions.

## Error Handling and Validation:

* **Pin Saving:** Validates pin_id and user_id fields; handles missing or invalid data with clear error messages.

* **Download Permissions:** Checks user authentication; denies unauthorized downloads.

## Permissions and Authentication:

* **Save Pin Permissions:** Only registered users can save pins.

* **Download Pin Permissions:** Only valid users with authorization can download pins.

* **Access Tokens:** Auth tokens passed in headers for both endpoints.





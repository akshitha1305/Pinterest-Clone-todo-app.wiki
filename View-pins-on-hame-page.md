# Architecture and components 
## Frontend 
### Key components:
This project includes main components like PinGrid (which displays pins in a responsive grid layout), SearchBar (for searching through pins), and FilterPanel (for filtering pins by different criteria)
### How components work together:
Here’s how different parts connect: The SearchBar sends search terms to the main PinGrid component, which uses them to call the API and show updated pins based on the user’s search.
## Backend:
### Server Structure:
Our server has organized routes (like api/pins) and controllers to handle data smoothly.
### Sample Endpoint:
GET /api/pins — This endpoint retrieves a list of pins. It can be filtered or searched by adding query parameters.
# API Documentation
## Endpoints:
GET /api/pins: This fetches a list of pins.
Optional Filters:
* ?category=: You can filter pins by category, like "art" or "food."
* ?q=: Search pins by keywords, like "nature" or "travel."
## Response Structures:
`{
  "data": [
    {
      "id": "pin123",
      "imageUrl": "https://example.com/image.jpg",
      "title": "Sample Pin",
      "category": "Travel"
    }
    // more pins follow here
  ],
  "pagination": {
    "currentPage": 1,
    "hasNextPage": true
  }
}
`
## Error Handlng
If the API can’t find any pins matching the search, it will show a 404 error, or a 500 error for server issues.

# Loading and Error states
# Page title: Loading and Error States 
### Loading Indicators:
Show a spinner or progress bar to let users know when pins are still loading.
### End of Content Message:
When there are no more pins to show, display a message like "You're all caught up!" so users know they’ve reached the end.
### Error Handling:
In case of issues like "No Network Connection," show a message with a retry button to help users reconnect.

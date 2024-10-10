Purpose of home page:
Displays the home page, where users can see pins. This is typically the first page after logging in.

Key Code:
useEffect(() => {
  // Fetch the pins when the component loads
  fetchPins();
}, []);

const fetchPins = async () => {
  const response = await fetch('/api/pins');
  const pinsData = await response.json();
  setPins(pinsData);
};


Functionality:
>Fetch and display a list of pins
>Provided search option.
>Display the pins in a grid format.

fetchPins() fetches pins from the backend when the component is mounted.
Uses useEffect() to trigger the pin fetching when the page loads.
Renders the pins in a grid format.


 # Feature of Theme Toggle

Users may choose between bright and dark themes with this function, which also retains their theme selection so it remains the same each time they use the program.

1. Theme Toggle Button: To alternate between bright and dark themes, a button marked "Toggle Theme" is included.
   - The 'toggle Theme' method is invoked when the button is pressed.

2. The function to toggle the theme ("toggleTheme"):
   This method adds or removes a CSS class named `"dark-mode"` from the `body` element to switch the theme.
    - It determines if `"dark-mode"` is in use.
    - The theme is set to "dark" if `"dark-mode"` is enabled; otherwise, it is set to "light."
    - The theme ("dark" or "light") that has been chosen is then stored in `localStorage` with the key "theme," in order for it to be recovered when the application is opened again.

3. App Start Loading the stored Theme: The app looks for a stored theme in `localStorage` when it loads.
   - The `"dark-mode"` class is applied to the `body` if the stored theme is `"dark"`.
   - It eliminates the `"dark-mode"` class and keeps the application in light mode by default if the stored theme is not `"dark"`.

## The Random Quote Display Feature

This feature shows a random inspirational saying from Kookie or Doraemon.

Selection of Random Quotes:

DoraemonQuotes and KookieQuotes are two predefined lists from which a random quotation is selected when the program loads.
From every list, one quotation is chosen at random and shown on the website.
Putting Images and Quotes on Display:

In the doraemon-container section, a GIF of Doraemon is displayed next to the randomly chosen Doraemon phrase.
In a similar manner, a GIF of Kookie is shown with the Kookie phrase in the kookie-container.
By enabling theme customization and presenting uplifting messages whenever the app is used, these capabilities improve the user experience.








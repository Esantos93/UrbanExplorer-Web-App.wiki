## Navigation & General UI

- Feedback: There should be a clear way to return to Home by clicking the logo in the top menu which should stay consistent throughout the app.

  - Action: Clicking the logo now resets the navigation state and brings the user back to the search (Home) page from any view.

- Feedback: The requirement to be logged in to save places is not explicitly communicated at the point of interaction.

  - Action: Implemented a fixed message on the main page that informs the user they must be logged in when attempting to save a favorite if no session is detected.

## Search & Filtering

- Feedback: The "Select Type" label for categories is confusing and it's not clear that a category must be selected to search.

  - Action: Changed the label to "Select Category" and added a validation message stating "Please select at least one category" when attempting a search without one.

- Feedback: Users had difficulty realizing they could select multiple categories and wanted the menu to stay open.

  - Action: Updated the category bar to remain open during multiple selections and improved the visual feedback for active filters.

- Feedback: Users wondered about language support for city searches (e.g., native names vs. English).

  - Action: Integrated multi-language support in the search bar, allowing users to find locations using both native and English names.

- Feedback: The category selection is hard to navigate when the list is long.

  - Action: Implemented autocomplete/elastic search within the category selection menu for quicker access.

## Results & Favorites

- Feedback: Results lack essential details like descriptions, city names, review scores, price indexes, or website links.

  - Action: Expanded the result cards to include location metadata, phone number and a direct link to the venue's website.

- Feedback: There is no visual confirmation when a site is successfully saved or removed.

  - Action: Added toast notifications and clear UI state changes (icon color/fill) to provide immediate feedback upon saving or removing a location.

- Feedback: Users need a better way to organize their saved locations.

  - Action: Implemented the ability to filter favorities by the city where they are located.
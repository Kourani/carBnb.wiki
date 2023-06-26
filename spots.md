
## List of all Spots 

### User Stories
As a site visitor or authenticated user, I want to see a list of spots offered for rent with a thumbnail image, location, and price.

### Criteria
* On the landing page of the site, I should see a tile list of all the spots.
* Each spot tile in the tile list should have a thumbnail image, the city, and the state of the spot.
* Each spot tile in the tile list should have a tooltip with the the name of the spot as the tooltip's text.
* Each spot tile in the tile list should have a star rating of "New" (if there are no review for that spot) or the average star rating of the spot as a decimal.
* Each spot tile in the tile list should have the price for the spot followed by the label "night".
* Clicking any part of the spot tile should navigate to that spot's detail page.

## View Spot Details 

### User Stories
* As a site visitor or authenticated user, I want to see a minimum of 1 image (preview image) on the spot's details page with:
> 1. The location, with the country
> 2. 1-5 spot images
> 3. The host's name
> 4. A description
> 5. The price

### Criteria
* On the spot's detail page, the following information should be present: a Heading <spot name>, Location: <city>, <state>, <country>, Images (1 large image and 4 small images), Text: Hosted by <first name>, <last name>, Paragraph: <description>, and the callout information box on the right, below the images.
* The callout information box on the right of the spot's detail page should state the price for the spot followed by the label "night", and have a "Reserve" button.
* When the "Reserve" button on the spot's detail page is clicked, it should open an alert with the text "Feature coming soon".

## Create a new Spot 

### User Stories 
* As an authenticated user, I want to create a spot to include in the listings.
* As an authenticated user, if I make a mistake while creating a spot, I want useful error messages (a.k.a. validation).
* As an authenticated user, when I successfully create a spot, I want to see its details immediately.

### Criteria 
* There should be a "Create a New Spot" button in the navigation bar to the left of the User Menu button for logged-in users.
* Upon clicking the "Create a New Spot" button, the user should be navigated to a blank form to gather the data for a new spot (see wireframe).
* On the new spot form, there should be: a title at the top with the text "Create a New Spot".
* The first section should include: a heading of "Where's your place located?", a caption of "Guests will only get your exact address once they booked a reservation.", and text inputs with labels and placeholders for "Country", "Street Address", "City", and "State" ("Latitude" and "Longitude" inputs are optional for MVP)
* The second section should include: a heading of "Describe your place to guests", a caption of "Mention the best features of your space, any special amentities like fast wifi or parking, and what you love about the neighborhood.", and a text area with a placeholder of "Please write at least 30 characters".
* The third section should include: a heading of "Create a title for your spot", a caption of "Catch guests' attention with a spot title that highlights what makes your place special.", and a text input with a placeholder of "Name of your spot".
* The fourth section should include: a heading of "Set a base price for your spot", a caption of "Competitive pricing can help your listing stand out and rank higher in search results.", and a number input with a placeholder of "Price per night (USD)".
* The fifth section should include: a heading of "Liven up your spot with photos", a caption of "Submit a link to at least one photo to publish your spot.", and five text inputs where the first input has a placeholder of "Preview Image URL" and the rest of the inputs have a placeholder of "Image URL".
* The submit button should have the text of "Create Spot".
* Validation messages must show at the top of the form or under each field with an error if the user tries to submit an incomplete form. Examples: a Required Field: " is required" (e.g. "Price per night is required", etc.), a Description Min Length: "Description needs 30 or more characters". Out of the five image URL inputs, only the first Image URL input (the Preview Image URL) is required.
* When a spot is successfully created, the user should automatically be navigated to the new spot's detail page.
* Navigating away and back to the create spot form form resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs, button disabled).

## Manage Spots 

### User Stories
* As an authenticated user, I want to be able to view the spots I have posted in one place.
* As an authenticated user, I want to be able to update a spot I posted.
* As an authenticated user, I want to be able to delete a spot I posted.
* As an authenticated user, if I have not posted any spots, I want to see a friendly message.

### Criteria 
* When opening the user drop down menu and selecting "Manage Spots", it should navigate the user to the spot management page which shows the the list of all the spots created by the user.
* The spot management page should contain a heading with the text "Manage Spots".
* If no spots have been posted yet by the user, show a "Create a New Spot" link, which links to the new spot form page, instead of the spot list.
* The spot management page should contain a spot tile list similar to the one in the landing page (thumbnail image, location, rating, price).
* Each spot in the spot tile list on the spot management page should contain an additional two buttons, "Update" and "Delete" buttons, below the city and state.
* Clicking any part of the spot tile should navigate to that spot's detail page.

## Update a Spot 

### User Stories 
* As an authenticated user, I want to update a spot I created.

### Criteria 
* Clicking "Update" on one of the spot tiles on the spot management page navigates the user to the update spot form which looks like the same as the create a new spot form, but pre-populated with the values stored in the database for the spot that was clicked, the title changed to "Update your Spot", and with a submit button text of "Update your Spot". Image URL inputs on the update spot form are optional for MVP.
* When the update form submission is successful, the user is navigated to the updated spot's details page.
* The updated spot's detail page should display the updated information. No refresh should be necessary.

## Delete a Spot

### User Stories
* As an authenticated user, I want to delete a spot I created.
* As an authenticated user, I want to be prompted to confirm deleting a spot before it happens.

### Acceptance Criteria
* Clicking "Delete" on one of the spot tiles on the spot management page opens a confirmation modal popup that should contain: a Title: "Confirm Delete", a Message: "Are you sure you want to remove this spot?", a Red button: "Yes (Delete Spot)", and a Dark grey button: "No (Keep Spot)".
* After a spot is deleted, it should be removed from the spot list in the spot management page and in the landing page. No refresh should be necessary.





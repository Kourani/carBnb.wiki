## View Rating and Reviews

### User Stories
* As a site visitor or authenticated user, when viewing the home page, I want to see the rating of each spot (average rounded to 1 decimal place).
* As a site visitor or authenticated user, when viewing a spot's details, I want to see the reviews posted for that spot. Starting with the most recent.
* As an authenticated user, if there are no reviews yet, I should see a prompt encouraging me to leave the first review.
* As a site visitor or authenticated user, I want to see the average rating for the spot rounded to the nearest single decimal place, followed by the number of reviews posted for that spot.

### Criteria
* When viewing the home page, each spot tile in the tile list must show the average star rating for that spot immediately below the thumbnail of the tile and to the right of the spot's name. The average star rating should have a star icon followed by the average star rating of all the reviews for that spot as a decimal (e.g. 3.0 or 4.89, NOT 3 or 5).
* When viewing a spot's detail page, the review summary info should be in two different places, the callout information box and the heading before the list of reviews. The review summary info should show the average star rating of all the reviews for that spot and the review count for that spot.
* The average star rating in the spot's detail page should have a star icon followed by the average star rating of all the reviews for that spot as a decimal (e.g. 3.0 or 4.89, NOT 3 or 5).
* If there are no reviews for the spot, the text, "New", should be next to the star icon instead.
* The review count on the spot's detail page should be an integer representing the total number of reviews for that spot followed by the text "Reviews" (e.g. "4 Reviews").
* If the review count is 1, it should show "1 Review" (not "1 Reviews").
* There should be a centered dot (·) between the star rating and the review count
* If the review count is zero (there are no reviews yet for this spot), it should not show the centered dot or the review count (only the average star rating should be displayed)
* When viewing the spot's detail page, show a list of the reviews for the spot below the spot's information with the newest reviews at the top, and the oldest reviews at the bottom.
* Each review in the review list must include: The reviewer's first name, the month and the year that the review was posted (e.g. December 2022), and the review comment text.
* If no reviews have been posted yet and the current user is logged-in and is NOT the owner of the spot, replace the reviews list with the text "Be the first to post a review!"

## Post a Review

### User Stories
* As an authenticated user, when viewing a spot's details, I want to leave a review about that spot.
* As an authenticated user, when posting a review, I want to set a star rating from 1 to 5.
* As an authenticated user, when posting a review, if I forgot to enter text or a rating for the message, I want to see a friendly error.

### Criteria
* If the current user is logged-in and they are viewing a spot's detail page for a spot that they HAVE NOT posted a review yet, a "Post Your Review" button shows between the rating/reviews heading and the list of reviews.
* If the current user is logged-in and they are viewing a spot's detail page for a spot that they are an owner of, the "Post Your Review" button should be hidden.
* If the current user is logged-in and they are viewing a spot's detail page for a spot that they HAVE posted a review for, the "Post Your Review" button should be hidden.
* If the current user is NOT logged-in and they are viewing a spot's detail page for a spot, the "Post Your Review" button should be hidden.
* Clicking "Post Your Review", opens a modal popup window containing the new review form.
* On the new review form, there should be a title at the top with the text "How was your stay?".
* There should be a comment text area with a placeholder of "Leave your review here...".
* There should be a star rating input ranging from 1 to 5 stars followed by a label of "Stars".
* The submit button should have the text of "Submit Your Review".
* The "Submit Your Review" button is disabled when there are fewer than 10 characters in the comment text area and when the star rating input has no stars selected.
* If a server error occurs, show it below the title. (But that shouldn't happen under normal circumstances).
* When the review is successfully created, the newly created review should show up at the top of the reviews list.
* When the review is successfully created, the average star rating and review summary info should be updated in both places.
* Closing the model resets any errors and clears all data entered. Once it reopens, it must be in the default state (no errors, empty inputs, button disabled).

## Delete a Review

### User Stories
* As an authenticated user, I want to be able to delete a review I posted.

### Criteria
* On a review that the logged-in user has posted, there should be a "Delete" button below the review's comment.
* On a review that the logged-in user did NOT post, the "Delete" button should be hidden.
* Clicking the "Delete" button on a review will open a confirmation modal popup window that should contain: a Title: "Confirm Delete", a Message: "Are you sure you want to delete this review?", a Red button: "Yes (Delete Review)", and a Dark grey button: "No (Keep Review)".
* Clicking the "Delete" button on a review should not delete the review. Clicking the "Yes (Delete Review)" button in the confirmation modal should delete the review.
* After a review is deleted, it should be removed from the review list in the review management page and in the spot's detail page. No refresh should be necessary.
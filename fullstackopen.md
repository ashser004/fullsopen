## Part 0

- Drew three sequence diagrams showing how a browser and server handle a notes app.
- In exercise 0.4, followed a note from form submission through the `POST` request and the redirect back to `/notes`.
- Traced what happens after that redirect. The browser loads the HTML, CSS, and JavaScript again, then requests `data.json` to display the updated notes.
- In exercise 0.5, followed the first visit to the single-page version. The browser loads `spa.js`, which fetches the notes and renders them on the page.
- In exercise 0.6, showed how adding a note changes in the single-page app. The browser sends the note and its timestamp as JSON, the server responds with `201 Created`, and the list updates without a page reload.

## Part 1

- Built `courseinfo` with separate React components for the course heading, the list of parts, and the exercise total. Each component gets its data through props.
- Built `unicafe` with three feedback buttons: good, neutral, and bad. Each click updates the corresponding count in React state.
- Turned those counts into a statistics table with the total, average score, and percentage of positive feedback. Before the first click, the app shows “No feedback given.”
- Built `anecdotes` so you can pick a random programming anecdote and vote for the one on screen.
- Tracked votes separately for all six anecdotes. The app shows the current leader and its vote count once the first vote comes in.

## Part 2

- Reworked `coursecontents` to handle multiple courses and different numbers of parts. It renders the parts from an array and uses `reduce` to total each course’s exercises.
- Built a phonebook where you can add a name and number, filter the contact list, and delete a contact after confirming.
- Handled duplicate names by asking whether to replace the existing number. The app also shows a message if the contact was already deleted on the server.
- Moved the phonebook’s HTTP calls into a `persons` service and used JSON Server with `db.json` to keep contacts between sessions.
- Built `countries` to fetch country data and narrow the results by name. A broad search asks you to be more specific, and a **Show** button opens a country from the results list.
- Added a country view with the capital, population, languages, and flag. It also requests the capital’s weather to show temperature, wind, and a weather icon.

## Part 3

- Built an Express backend for the Part 2 phonebook. Its `/api/persons` routes list contacts, fetch one by ID, add a contact, update it, and delete it.
- Stored contacts in MongoDB through Mongoose. API responses expose a string `id` that the frontend can use.
- Added rules for new contacts. Names must be unique and at least three characters long, and phone numbers must be at least eight characters long.
- Handled malformed IDs and validation errors with `400` responses. Looking up a valid ID that has no matching contact returns `404`.
- Added an `/info` page that reads the contact count from the database and shows the server’s local date, time, and time zone.
- Used Morgan to log requests and configured Express to serve the built React frontend, so the phonebook and its API can run from the same server.

## Part 4

- Built the Bloglist API to save a blog’s title, author, URL, and likes, along with the user who added it.
- Added user registration and login. Passwords are hashed with bcrypt, and a successful login returns a signed token.
- Used that token to link new blogs to the signed-in user and check ownership before updating or deleting a blog.
- Wrote helpers to total likes, find the most-liked blog, and identify the authors with the most posts or likes.
- Wrote Jest tests for those helpers using empty lists, single blogs, and larger collections.
- Added API tests with Supertest for creating, reading, updating, and deleting blogs. The tests also cover missing fields, the default of zero likes, duplicate usernames, and short credentials.

## Part 5

- Built a React frontend for the Bloglist API. It restores the signed-in user from local storage after a refresh and clears the saved login on logout.
- Added a form for submitting blogs and a toggle to keep it out of the way until you need it.
- Made each blog expandable. The list starts with the title and author, and **View** reveals the URL, likes, and available actions.
- Sorted blogs by likes and added a confirmation prompt before deletion that names the blog you’re about to remove.
- Wrote component tests for expanding a blog and submitting the blog form, including what data the form passes back.
- Wrote Cypress tests for successful and failed logins, creating a blog, liking it, deleting it as its creator, and checking the order after voting.

## Part 6

- Rebuilt the Unicafe feedback counter with Redux. The buttons dispatch actions for good, OK, and bad feedback, and a reset action clears all three counts.
- Wrote reducer tests to check how the feedback state changes and that updates leave the previous state intact.
- Rebuilt the anecdotes app with separate reducers for the anecdotes, the search filter, and notifications.
- Used asynchronous Redux actions to load anecdotes from JSON Server and save new anecdotes and votes back to `db.json`.
- Added a case-insensitive text filter and sorted matching anecdotes by vote count, so you can search and still see the most popular result first.
- Added a short notification after voting that names the anecdote you picked.

## Part 7

- Gave the routed anecdotes app separate URLs for the list, individual anecdotes, the creation form, and the About page. You can now bookmark a specific anecdote.
- Extracted a `useField` hook for form inputs. The creation form uses it to track each field and clear the fields together.
- Revisited country search with a `useCountry` hook that looks up a country by its full name when the search changes.
- Built a `useResource` hook for `ultimate-hooks`. The same code fetches and creates notes or phonebook entries depending on which API URL it receives.
- Moved Bloglist’s blogs, users, login state, and notifications into Redux so the different pages can share them.
- Added user pages showing which blogs each person submitted, plus individual blog pages where you can read and add comments.
- Used React Bootstrap for Bloglist’s tables and buttons, and added navigation between the blog and user views.

## Part 8

- Built a library backend with Apollo Server and MongoDB, with GraphQL types for books, authors, and users.
- Added queries to list books and authors, count them, and filter books by author, genre, or both. Each author’s book count comes from their saved books.
- Added a mutation for saving a book. It rejects duplicate titles and creates an author record when the author is new to the library.
- Added account creation and token-based login. The backend checks the signed-in user before adding a book or editing an author’s birth year.
- Built the React frontend with Apollo Client. You can browse authors, filter books by genre, add a book, and update an author’s birth year.
- Added a recommendations page that looks up your favorite genre from your profile and requests books that match it.

## Part 9

- Built a TypeScript BMI calculator and exposed it through `GET /bmi`. It reads height in centimeters and weight in kilograms and returns a BMI category.
- Added `POST /exercises` to compare daily exercise hours with a target. The response includes training days, average hours, a rating, and whether the target was met.
- Rebuilt `courseinfo` with typed React props. Each kind of course part can carry its own details, such as a group project count, submission link, or comment.
- Built the Patientor backend with routes for listing patients, looking up one patient, adding a patient, and fetching diagnosis codes.
- Validated incoming patient details, including date of birth and gender, before assigning a new ID and adding the patient to the in-memory records.
- Connected the Patientor frontend to the API. The patient list links to individual records, and the **Add New Patient** form updates the list after a successful submission.
- Gave hospital visits, occupational healthcare visits, and health checks their own components. TypeScript checks that the patient page handles every entry type.

User Stories and Acceptance Tests
---------------------------------

Each user story is written from the perspective of a role (visitor, registered user, host, participant or admin) and describes the goal and benefit. Acceptance test cases indicate how to verify the story’s completion. Stories are grouped by category. In the test cases below, steps represent actions a tester would perform in the finished web application.

### Summary Table

| ID                                                 | Category                                             | Brief Title|
| -------------------------------------------------: | ---------------------------------------------------- | ---------- |
|  [US‑1](#us1--register-an-account)                 | [User management](#user-management)                  | Register an account|
|  [US‑2](#us2--log-in)                              | [User management](#user-management)                  | Log in |
|  [US‑3](#us3--edit-profile)                        | [User management](#user-management)                  | Edit profile |
|  [US‑4](#us4--create-a-trip)                       | [Trip management](#trip-management)                  | Create a trip |
|  [US‑5](#us5--view-list-of-trips)                  | [Trip management](#trip-management)                  | View list of trips |
|  [US‑6](#us6--edit-or-delete-a-trip)               | [Trip management](#trip-management)                  | Edit/delete a trip |
|  [US‑7](#us7--invite-participants)                 | [Trip management](#trip-management)                  | Invite participants |
|  [US‑8](#us8--accept-or-decline-invitations)       | [Trip management](#trip-management)                  | Accept/decline invitations |
|  [US‑9](#us9--add-a-destination)                   | [Itinerary management](#itinerary-management)        | Add a destination |
| [US‑10](#us10--reorder-destinations)               | [Itinerary management](#itinerary-management)        | Reorder destinations |
| [US‑11](#us11--remove-a-destination)               | [Itinerary management](#itinerary-management)        | Remove a destination |
| [US‑12](#us12--add-an-activitypoi)                 | [Itinerary management](#itinerary-management)        | Add an activity/POI |
| [US‑13](#us13--remove-or-edit-an-activity)         | [Itinerary management](#itinerary-management)        | Remove/edit an activity |
| [US‑14](#us14--display-route-map)                  | [Routing & maps](#routes-and-maps)                   | Display route map |
| [US‑15](#us15--calculate-travel-time-and-distance) | [Routing & maps](#routes-and-maps)                   | Calculate time & distance |
| [US‑16](#us16--optimise-itinerary-order)           | [Routing & maps](#routes-and-maps)                   | Optimise itinerary order |
| [US‑17](#us17--view-place-details)                 | [Places & POI](#place-and-poi-information)           | View place details |
| [US‑18](#us18--filter-and-sort-search-results)     | [Places & POI](#place-and-poi-information)           | Filter & sort search results |
| [US‑19](#us19--display-weather-forecast)           | [Weather](#weather)                                  | Display weather forecast |
| [US‑20](#us20--weather-and-travel-alerts)          | [Weather](#weather)                                  | Weather & travel alerts |
| [US‑21](#us21--share-itinerary-and-live-edits)     | [Collaboration & Voting](#collaboration-and-voting)  | Share itinerary & live edits |
| [US‑22](#us22--vote-on-activities)                 | [Collaboration & Voting](#collaboration-and-voting)  | Vote on activities |
| [US‑23](#us23--comments-and-discussion)            | [Collaboration & Voting](#collaboration-and-voting)  | Comments & discussion |
| [US‑24](#us24--track-trip-budget)                  | [Budgeting](#budget-and-expense-tracking)            | Track trip budget |
| [US‑25](#us25--expense-sharing)                    | [Budgeting](#budget-and-expense-tracking)            | Expense sharing |
| [US‑26](#us26--reminders-and-notifications)        | [Notifications](#notifications-and-reminders)        | Reminders & notifications |
| [US‑27](#us27--aigenerated-itinerary-suggestions)  | [Enhancements](#future-enhancements-stretch-stories) | AI‑generated itinerary |
| [US‑28](#us28--import-bookings-from-email)         | [Enhancements](#future-enhancements-stretch-stories) | Import bookings from email |

### User Management

#### **US‑1 – Register an account**

_As a visitor, I want to create an account with my name, email and password so that I can save and manage my trips._

Acceptance tests:

1.  **TC‑1.1 (Successful registration):** Given the visitor is on the sign‑up form, when they enter a unique name, a valid email address and a strong password and submit the form, then a user account is created and a confirmation message is shown, and the user is redirected to the dashboard.

2.  **TC‑1.2 (Existing email):** Given an existing user account, when the visitor enters the same email on the sign‑up form and submits, then the system displays an “email already exists” validation message and the account is not created.

3.  **TC‑1.3 (Weak password):** When the visitor enters a password that does not meet the minimum strength criteria, the form displays an error explaining the requirement and prevents submission.


#### **US‑2 – Log in**

_As a registered user, I want to log in with my email and password so that I can access my saved trips._

Acceptance tests:

1.  **TC‑2.1 (Successful login):** Given a registered user, when they enter correct credentials on the login form and submit, then they are authenticated and taken to their dashboard.

2.  **TC‑2.2 (Invalid credentials):** When the user enters an incorrect email or password, a generic “invalid credentials” message is displayed and the login form remains.

3.  **TC‑2.3 (Remember me):** When the user selects the “remember me” option and logs in, a persistent session cookie is created so that they remain logged in on subsequent visits until they explicitly log out.


#### **US‑3 – Edit profile**

_As a user, I want to edit my profile (name, email, password and preferences) so that my account information stays up to date._

Acceptance tests:

1.  **TC‑3.1:** Given the user is logged in and on the profile page, when they change their name and save, then their new name appears in their profile and across the application.

2.  **TC‑3.2:** When the user attempts to update their email to an address already used by another account, the system prevents the update and shows an error.

3.  **TC‑3.3:** When the user changes their password and confirms it correctly, the system updates the password and requires the old password for verification.


### Trip Management

#### **US‑4 – Create a trip**

_As a user, I want to create a new trip by providing a name, start date, end date, optional budget and optional participants so that I can plan my travel._

Acceptance tests:

1.  **TC‑4.1:** When the user completes all required fields (name and dates) and clicks “Save”, a new trip appears in their dashboard with the correct details.

2.  **TC‑4.2:** If the end date precedes the start date, the form displays a validation error and the trip is not created.

3.  **TC‑4.3:** If the user enters a non‑numeric budget value, the form warns them and prevents submission.


#### **US‑5 – View list of trips**

_As a user, I want to see a list of my trips with names, dates and key destinations so that I can quickly access them._

Acceptance tests:

1.  **TC‑5.1:** After logging in, the dashboard displays cards for each trip owned by or shared with the user; each card shows the trip name, date range and a summary of destinations.

2.  **TC‑5.2:** When the user clicks on a trip card, the system navigates to the itinerary details page for that trip.


#### **US‑6 – Edit or delete a trip**

_As a trip owner, I want to update trip information or delete a trip so that outdated or cancelled plans are handled._

Acceptance tests:

1.  **TC‑6.1 (Edit):** On the trip settings page, changing the trip name or dates and saving updates the information across the app.

2.  **TC‑6.2 (Delete):** When the owner clicks “Delete” and confirms, the trip is removed from their dashboard and all participants lose access.

3.  **TC‑6.3 (Permission):** Participants who are not hosts cannot edit or delete the trip; they only see a read‑only view.


#### **US‑7 – Invite participants**

_As a trip host, I want to invite other users by email and assign a role (participant/host) so that we can plan together._

Acceptance tests:

1.  **TC‑7.1:** On the participants page, entering a valid email and sending an invitation adds the invitee to the trip with status “invited” and sends them an email notification.

2.  **TC‑7.2:** When the invitee clicks the invitation link and accepts, they are added as a participant and appear in the participant list with status “accepted”.

3.  **TC‑7.3:** If the invitee declines or the host revokes the invitation, the status becomes “declined” and they no longer have access.


#### **US‑8 – Accept or decline invitations**

_As an invited user, I want to accept or decline a trip invitation so that I control which trips appear in my dashboard._

Acceptance tests:

1.  **TC‑8.1:** When an invited user clicks the “Accept” button in the invitation email or on the notifications page, the trip is added to their dashboard with role “participant”.

2.  **TC‑8.2:** When the user declines, the trip does not appear on their dashboard and the host sees the status as declined.


### Itinerary management

#### **US‑9 – Add a destination**

_As a user, I want to add a destination (city or place) to my trip, specifying the visit order and dates, so that it appears in the itinerary._

Acceptance tests:

1.  **TC‑9.1:** On the “Add Destination” form, when the user selects a place via the search/autocomplete field, picks start and end dates, and clicks “Add”, the destination appears in the itinerary list in the correct order.

2.  **TC‑9.2:** The system validates that the new destination dates fall within the trip’s overall date range and do not overlap incorrectly with other destinations; otherwise it warns the user.


#### **US‑10 – Reorder destinations**

_As a user, I want to reorder destinations in my itinerary by dragging them so that I can optimize travel order._

Acceptance tests:

1.  **TC‑10.1:** Dragging a destination card up or down within the itinerary list updates the displayed order and the associated route segments accordingly.

2.  **TC‑10.2:** After reordering, the map refreshes to show the new route and travel times reflect the new sequence.


#### **US‑11 – Remove a destination**

_As a user, I want to remove a destination from my itinerary so that I can adjust plans._

Acceptance tests:

1.  **TC‑11.1:** Clicking a “Delete” icon on a destination prompts a confirmation; confirming removes the destination and updates route segments and activities.

2.  **TC‑11.2:** If the destination had associated activities, the system asks whether to delete those or reassign them to another destination.


#### **US‑12 – Add an activity/POI**

_As a user, I want to search for points of interest and add them as activities to a destination, specifying a date and time._

Acceptance tests:

1.  **TC‑12.1:** In the destination view, entering a query (e.g., “museum”) into the search field triggers an autocomplete using Google Places API and displays a list of matching POIs with names, ratings, addresses and photos.

2.  **TC‑12.2:** Selecting a POI and choosing a schedule adds the activity to the destination; it appears in the itinerary under the destination with the scheduled time.

3.  **TC‑12.3:** The activity record stores the place ID so that details can be retrieved later from the Places API.


#### **US‑13 – Remove or edit an activity**

_As a user, I want to modify or delete an activity so that the itinerary stays accurate._

Acceptance tests:

1.  **TC‑13.1:** Changing the scheduled time of an activity updates its position in the destination’s schedule.

2.  **TC‑13.2:** Deleting an activity removes it from the itinerary and, if multiple participants voted for it, warns them of the change.


### Routes and Maps

#### **US‑14 – Display route map**

_As a user, I want to see my destinations plotted on a map with route lines connecting them so that I can visualize the journey._

Acceptance tests:

1.  **TC‑14.1:** On the itinerary page, a map component shows markers for each destination in sequence and lines connecting them.

2.  **TC‑14.2:** When the user adds or reorders destinations, the map refreshes to reflect the new route.


#### **US‑15 – Calculate travel time and distance**

_As a user, I want to know the travel time and distance between destinations using my preferred travel mode (driving, walking, transit or bicycling) so that I can plan schedules._

Acceptance tests:

1.  **TC‑15.1:** When the user selects a travel mode, the system calls Google’s Directions API to calculate a route, which returns travel time, distance and detailed steps.

2.  **TC‑15.2:** The route summary and times are displayed in the itinerary and update when the user changes modes or order.


#### **US‑16 – Optimise itinerary order**

_As a user, I want the system to suggest an optimised sequence of destinations to minimise travel time or distance._

Acceptance tests:

1.  **TC‑16.1:** Given multiple destinations, the user clicks “Optimise”, and the system calculates the most efficient sequence by calling a route optimisation algorithm (using Google’s Route Optimization API or custom logic) and displays the suggested order.

2.  **TC‑16.2:** The user can accept or reject the suggestion; if accepted, the itinerary order and map update accordingly.


### Place and POI Information

#### **US‑17 – View place details**

_As a user, I want to view detailed information about a place (address, rating, opening hours, description and photos) so that I can decide whether to visit it._

Acceptance tests:

1.  **TC‑17.1:** When the user selects a POI from search results, a details panel opens showing information fetched from the Places API, including address, rating, phone number and opening hours.

2.  **TC‑17.2:** The details panel displays at least one photo and a link to the official website if available.


#### **US‑18 – Filter and sort search results**

_As a user, I want to filter POI search results by category (e.g., restaurant, museum, park) and rating and sort them by distance or rating._

Acceptance tests:

1.  **TC‑18.1:** The search interface provides filter checkboxes for categories and a rating slider; applying filters updates the result list accordingly.

2.  **TC‑18.2:** Sorting options (distance, rating) reorder the list without requiring a new search.


### Weather

#### **US‑19 – Display weather forecast**

_As a user, I want to see the weather forecast for each destination during my trip so that I can plan outfits and activities._

Acceptance tests:

1.  **TC‑19.1:** For each destination, the system calls OpenWeatherMap’s One Call service and displays a summary of daily forecasts (temperature, conditions, precipitation chance) for the dates of stay.

2.  **TC‑19.2:** Clicking a forecast shows hourly details; the data reflects current conditions compiled from diverse sources like models, satellites and weather stations.


#### **US‑20 – Weather and travel alerts**

_As a user, I want to receive alerts for severe weather or road conditions affecting my trip._

Acceptance tests:

1.  **TC‑20.1:** When a severe weather alert is issued for a destination date, the system sends a notification to all trip participants with details and recommended actions.

2.  **TC‑20.2:** Road risk alerts (e.g., heavy snow) appear on the itinerary page and suggest alternative travel modes.


### Collaboration and Voting

#### **US‑21 – Share itinerary and live edits**

_As a trip participant, I want to view and edit the shared itinerary so that everyone stays on the same page._

Acceptance tests:

1.  **TC‑21.1:** Participants see the same itinerary in real time; when one user adds a destination or activity, others see it immediately without page refresh.

2.  **TC‑21.2:** Only hosts can edit trip dates and delete the trip, while participants can add activities but not remove other participants.


#### **US‑22 – Vote on activities**

_As a group, we want to vote on activities or restaurants so that majority preferences determine what goes into the itinerary._

Acceptance tests:

1.  **TC‑22.1:** The host selects an activity for voting, sets a voting deadline and assigns a number of votes per participant.

2.  **TC‑22.2:** Participants cast votes before the deadline; once the voting period ends, the system calculates results and the host can add the winning activities to the itinerary.

3.  **TC‑22.3:** Participants cannot vote multiple times for the same activity unless the host allows multiple votes.


#### **US‑23 – Comments and discussion**

_As a participant, I want to post comments on destinations or activities so that we can discuss plans and share ideas._

Acceptance tests:

1.  **TC‑23.1:** Each destination and activity has a comment thread; participants can post, edit and delete their own comments.

2.  **TC‑23.2:** New comments trigger a notification for other participants.


### Budget and Expense Tracking

#### **US‑24 – Track trip budget**

_As a host, I want to record the total budget for the trip and optionally add expenses per destination so that we can monitor spending._

Acceptance tests:

1.  **TC‑24.1:** The host enters a budget amount when creating or editing a trip; the budget appears in the trip summary and can be updated.

2.  **TC‑24.2:** Users can add expenses (category, amount, description, associated destination); the system updates the remaining budget and displays a breakdown.

3.  **TC‑24.3:** When the sum of expenses exceeds the budget, the system highlights the overage and notifies participants.


#### **US‑25 – Expense sharing**

_As a group, we want to split expenses among participants according to shares or percentages so that we know who owes what._

Acceptance tests:

1.  **TC‑25.1:** For each expense, the user selects participants and assigns amounts or percentages; the system calculates and records each person’s share.

2.  **TC‑25.2:** A “Balances” view shows how much each participant owes or is owed; payments can be marked as settled.


### Notifications and Reminders

#### **US‑26 – Reminders and notifications**

_As a user, I want to receive reminders for upcoming trip dates, voting deadlines, new comments and weather alerts so that I stay informed._

Acceptance tests:

1.  **TC‑26.1:** Users can opt into email or in‑app notifications for specific events (trip start, new activity, comment, weather alert).

2.  **TC‑26.2:** Notifications include a timestamp and link back to the relevant trip or page.

3.  **TC‑26.3:** Marking a notification as read removes it from the unread count but keeps it in the notification history.


### Future Enhancements (Stretch Stories)

#### **US‑27 – AI‑generated itinerary suggestions**

_As a user, I want the system to suggest a balanced itinerary (e.g., mix of culture, food and nature) based on my interests so that I have a starting point._ (Based on user feedback, optional feature.)

#### **US‑28 – Import bookings from email**

_As a user, I want to forward booking confirmation emails (flights, hotels) and have the trip automatically populated._ (Optional advanced feature similar to Wanderlog’s auto‑fill.)
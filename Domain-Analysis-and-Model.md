Domain Analysis
---------------

### Domain Overview

The domain concerns **trip planning and management** for individuals and groups. Users create trips, specify dates and budgets, add destinations and activities, invite collaborators and track routes, weather and costs. They search for points of interest (POIs), view detailed place information, and integrate weather forecasts and images. Collaboration features allow participants to propose activities, vote, and share expenses. Notifications remind users about upcoming trips, deadlines and weather alerts.

### Domain Model

Entities and relationships are summarized below and visualized in the domain diagram. Each entity encapsulates data and behavior relevant to the domain:

*   #### **USer:** registered person with personal details and preferences; can own trips and participate in others’ trips.

*   **Trip:** the overarching container for an itinerary; owned by a user; has a name, start/end dates, budget and list of destinations. A trip may have participants.

*   **TripParticipant:** links users to trips and includes a role (host/participant) and status (invited, accepted). Hosts can invite or remove participants.

*   **Destination:** a stop within a trip associated with a geographic place; includes start/end dates, order, notes and links to forecast, photos and activities.

*   **RouteSegment:** segment between two destinations; stores travel mode, distance and duration computed via the Directions API.

*   **Activity:** a planned activity or point of interest associated with a destination; linked to a place and scheduled time.

*   **Place:** abstraction of a geographic location (city, landmark or venue). Details (name, address, coordinates, rating, photos, opening hours) are fetched via Google’s Places API.

*   **WeatherForecast:** weather information for a destination and date/time; pulled from OpenWeatherMap.

*   **Photo:** image representing a destination or activity; originates from the Places API or Unsplash.

*   **Notification:** message sent to a user about events (e.g., trip starting soon, vote closing, severe weather).


Below is the domain model diagram showing the primary entities and their relationships:

The diagram emphasises that a **Trip** has many **Destinations**, **RouteSegments** and **Participants**; each **Destination** references a **Place**, can contain multiple **Activities**, **WeatherForecasts** and **Photos**; and notifications are sent to users. **RouteSegment** objects capture the travel mode, distance and duration between two destinations using the Directions API.
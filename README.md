# À toute

À toute helps groups find a fair place to meet. Everyone supplies a starting point, the app compares travel times, and the group chooses a nearby venue.

[Product preview](https://a-tte.fr/)

## How it works

- Collect each participant’s starting location.
- Compare routes and show the travel time for each person.
- Explore places around the suggested meeting area.

## Stack and architecture

The mobile client uses Expo, React Native, TypeScript and MapLibre. A Hono API runs on Node.js and uses PostgreSQL through Drizzle. Shared TypeScript packages contain core and shared logic, and Next.js powers the public site.

The design challenge is to compare what each route costs in travel time so the group can see the trade-offs when choosing a location.

## My role

I develop the product end to end, from the mobile experience and maps to the API, shared logic and public site.

The mobile app is being finalized. The public site presents the product and its meeting workflow.

## Screenshots

<img src="assets/showcase/search.jpg" alt="Entering sample starting points for a group" width="250">

<img src="assets/showcase/travel-times.jpg" alt="Calculating the meeting area" width="250">

<img src="assets/showcase/meeting-area.jpg" alt="Comparing sample travel times at the proposed meeting point" width="250">

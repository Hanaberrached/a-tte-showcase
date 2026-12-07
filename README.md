# À toute

Project showcase by Hana Berrached.

À toute finds the fairest meeting point for 2 to 6 people in the Paris region from everyone’s real transit time, then suggests places nearby. Each person adds where they leave from, gets told when to go and sees when the others arrive.

[Product preview](https://a-tte.fr/)

## How it works

- Collect each participant’s starting location.
- Compare routes and show the travel time for each person.
- Explore places around the suggested meeting area.

## Screenshots

<p align="center"><img src="assets/screens/atte-landing-desktop.webp" width="88%" alt="Landing page on desktop"></p>
<p align="center">
  <img src="assets/screens/atte-app-search-six.webp" width="30%" alt="Adding up to six starting points">
  <img src="assets/screens/atte-app-fairest.webp" width="30%" alt="The fairest spot with each person's travel time">
  <img src="assets/screens/atte-app-spots.webp" width="30%" alt="24 possible spots on the map">
</p>
<p align="center">
  <img src="assets/screens/atte-app-bars.webp" width="30%" alt="Bars around the chosen spot">
  <img src="assets/screens/atte-app-place.webp" width="30%" alt="Venue details">
  <img src="assets/screens/atte-app-plan-top.webp" width="30%" alt="The plan, with when each person should leave">
</p>

<sub>Screenshots come from the Android build of the app in light and dark themes, in English and French, with fictional demo data.</sub>

## Stack and architecture

The mobile client uses Expo, React Native, TypeScript and MapLibre. A Hono API runs on Node.js and uses PostgreSQL through Drizzle. Shared TypeScript packages contain core and shared logic, and Next.js powers the public site.

The design challenge is to compare what each route costs in travel time so the group can see the trade-offs when choosing a location.

## My role

I develop the product end to end, from the mobile experience and maps to the API, shared logic and public site.

The public site presents the product and its meeting workflow.

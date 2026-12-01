# À toute

À toute finds the fairest meeting point for 2 to 6 people in the Paris region from everyone’s real transit time, then suggests places nearby. Each person adds where they leave from, gets told when to go and sees when the others arrive.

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

The public site presents the product and its meeting workflow.

## Landing

<p align="center"><img src="assets/screens/landing-desktop.webp" width="88%" alt="Landing page on desktop"></p>
<p align="center">
  <img src="assets/screens/landing-steps-desktop.webp" width="49%" alt="How it works on the landing page"> <img src="assets/screens/landing-times-desktop.webp" width="49%" alt="Everyone's time shown on the landing page">
</p>
<p align="center">
  <img src="assets/screens/landing-mobile-1.webp" width="30%" alt="Landing page on mobile: hero">
  <img src="assets/screens/landing-mobile-2.webp" width="30%" alt="Landing page on mobile: step one">
  <img src="assets/screens/landing-mobile-3.webp" width="30%" alt="Landing page on mobile: everyone's time">
</p>

<sub>Public site at [a-tte.fr](https://a-tte.fr/), available in French and English.</sub>

## Inside the app

Everyone adds a starting point, picks a time and a mood, and the app computes the fairest spots from each person's real transit time.

<p align="center">
  <img src="assets/screens/app-search-six.webp" width="30%" alt="Adding up to six starting points">
  <img src="assets/screens/app-search-mood.webp" width="30%" alt="Choosing what to do">
  <img src="assets/screens/app-calc.webp" width="30%" alt="Computing the fairest spots">
</p>
<p align="center">
  <img src="assets/screens/app-spots.webp" width="30%" alt="24 possible spots on the map">
  <img src="assets/screens/app-list.webp" width="30%" alt="Spots ranked by time gap">
  <img src="assets/screens/app-fairest.webp" width="30%" alt="The fairest spot with each person's travel time">
</p>
<p align="center">
  <img src="assets/screens/app-station.webp" width="30%" alt="Detail of a starting point">
  <img src="assets/screens/app-bars.webp" width="30%" alt="Bars around the chosen spot">
  <img src="assets/screens/app-culture.webp" width="30%" alt="Cultural venues around the chosen spot">
</p>
<p align="center">
  <img src="assets/screens/app-place.webp" width="30%" alt="Venue details">
  <img src="assets/screens/app-plan-top.webp" width="30%" alt="The plan, with when each person should leave">
  <img src="assets/screens/app-plan-bottom.webp" width="30%" alt="Share the meetup or open the route">
</p>

<sub>Screenshots come from the Android build of the app in light and dark themes, in English and French, with fictional demo data.</sub>

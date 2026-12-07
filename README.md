<img width="790" height="4636" alt="10-mobile" src="https://github.com/user-attachments/assets/5ed77968-fd37-457c-86c2-4bb0e0d868f2" />
<img width="1600" height="1085" alt="09-help" src="https://github.com/user-attachments/assets/15074ae7-defa-486a-af06-1dc5882119ca" />
<img width="1600" height="1515" alt="08-account" src="https://github.com/user-attachments/assets/6d81a07b-c149-475e-9efb-46a3b9a1ff6c" />
<img width="1600" height="2078" alt="07-red-bus" src="https://github.com/user-attachments/assets/4f507bfd-442a-4a82-a7bd-bcbddedaed47" />
<img width="1600" height="1488" alt="06-point-service" src="https://github.com/user-attachments/assets/9a36a9e3-a23d-4fe3-aa45-bfd15ee970ea" />
<img width="1600" height="1835" alt="05-other-place-search" src="https://github.com/user-attachments/assets/22c5198d-478c-4128-befa-9ff2c4073458" />
<img width="1600" height="1745" alt="04-home-to-fast-full-points" src="https://github.com/user-attachments/assets/8120f946-7303-4372-9252-ed218facdb12" />
<img width="1600" height="1983" alt="03-ticket-summary" src="https://github.com/user-attachments/assets/67dc1a4a-366b-4419-8efa-4651711bb2b6" />
<img width="1600" height="1641" alt="02-fast-to-home-result" src="https://github.com/user-attachments/assets/aacdb6df-0128-43e8-92c1-079557a0ca6f" />
<img width="1600" height="1011" alt="01-home" src="https://github.com/user-attachments/assets/06c59533-f11f-4ef4-bc1e-ee8a0c9c8b29" />
<div align="center">
 
<img src="assets/images/routemate-icon.svg" alt="RouteMate logo" width="140" />
 
# RouteMate
 
### Your Way To and From FAST
 
**A smart commute comparison website for FAST-NUCES students in Karachi.**
Pick your stop, and RouteMate compares the university **Point Service** with the public **Red Bus** and tells you which one to take, what it costs, and where to change buses.
 
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![No Dependencies](https://img.shields.io/badge/dependencies-none-8b5cf6?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/license-MIT-34d399?style=for-the-badge)
 
[Live Demo](https://YOUR-USERNAME.github.io/RouteMate/) · [Report a Bug](../../issues) · [Request a Feature](../../issues)
 
<img src="docs/screenshots/01-home.png" alt="RouteMate home page" width="900" />
 
</div>
 
---
 
## Table of Contents
 
1. [About the Project](#about-the-project)
2. [The Problem](#the-problem)
3. [Features](#features)
4. [Screenshots](#screenshots)
5. [How the Recommendation Works](#how-the-recommendation-works)
6. [Tech Stack](#tech-stack)
7. [Project Structure](#project-structure)
8. [Getting Started](#getting-started)
9. [Deploying with GitHub Pages](#deploying-with-github-pages)
10. [Code Walkthrough](#code-walkthrough)
11. [Customising the Data](#customising-the-data)
12. [Known Limitations](#known-limitations)
13. [Roadmap](#roadmap)
14. [Team](#team)
15. [License](#license)
 
---
 
## About the Project
 
Students at FAST travel from every corner of Karachi. The university runs **Point buses** (flat fare **Rs. 80**) while the public **Red Bus** network (**Rs. 100** to reach FAST) also serves many of the same areas. Routes, stops and seat availability live in different places, so every student ends up checking each one by hand.
 
**RouteMate puts it all in one place.** It is a lightweight, multi-page website built with plain HTML, CSS and JavaScript. There is no framework, no build step and no backend, so it opens in any browser, including on a phone.
 
## The Problem
 
| Question a student asks | What RouteMate answers |
| --- | --- |
| Which Point or Red Bus should I take for my stop? | Shows the Point number, or the Red Bus route to catch |
| Which one is cheaper? | Compares Rs. 80 (Point) against Rs. 100 (Red Bus) |
| Does the Point still have seats? | Shows seats left, or **FULL** |
| What if the Red Bus doesn't go straight to FAST? | Works out the change-over stop to **Route 9** |
 
## Features
 
- **Two-way planning.** Start from **FAST University** (going home) or from **Home** (coming to FAST).
- **Smart comparison.** Compares Point Service and Red Bus side by side and marks the winner with a **Best choice** badge.
- **Live seat check.** Points with no seats are flagged **FULL**, and the app falls back to the Red Bus automatically.
- **Change-over planner.** Only Red Bus **Route 9** reaches FAST, so for any other route RouteMate finds the best stop to switch to or from Route 9.
- **Search by typing.** Can't find your stop in the list? Choose **Other** and type part of its name.
- **Preference filter.** Compare both, or ask for only Point Service or only Red Bus.
- **Ticket request.** One click generates a ticket summary and reduces the Point's seat count.
- **Information pages.** Full tables of every Point route and every Red Bus route, with links to the maps.
- **Account and Help pages.** A sign-up form, a complaint form and a downloadable **sample ticket slip** (PDF).
- **Responsive dark-purple theme.** One shared stylesheet gives every page the same look, and the layout works on phones.
- **Zero dependencies.** Nothing to install; just open the file.
 
## Screenshots
 
### Home: pick where you are starting from
 
<p align="center"><img src="docs/screenshots/01-home.png" alt="Home page" width="900" /></p>
 
### Recommendation: Point Service wins (FAST to Water Pump)
 
Point **D4** serves Water Pump for Rs. 80 with 7 seats left, so it is marked **Best choice**. The Red Bus alternative (Route 9 to Tower, then Route 4) costs Rs. 100.
 
<p align="center"><img src="docs/screenshots/02-fast-to-home-result.png" alt="Recommendation result" width="900" /></p>
 
### Ticket request summary
 
<p align="center"><img src="docs/screenshots/03-ticket-summary.png" alt="Ticket request summary" width="900" /></p>
 
### Point is full: automatic Red Bus fallback (Home to FAST from Gulshan e Hadeed)
 
Point **F9** is full, so RouteMate recommends Red Bus Route 9 directly to FAST.
 
<p align="center"><img src="docs/screenshots/04-home-to-fast-full-points.png" alt="Point full, Red Bus fallback" width="900" /></p>
 
### Search by typing and a Red Bus change-over
 
Typing a place such as `malir` finds a matching stop. No Point goes there, so the Red Bus plan includes a change from Route 9 to another route.
 
<p align="center"><img src="docs/screenshots/05-other-place-search.png" alt="Other place search" width="900" /></p>
 
### Point Service information
 
<p align="center"><img src="docs/screenshots/06-point-service.png" alt="Point Service page" width="900" /></p>
 
### Red Bus information
 
<p align="center"><img src="docs/screenshots/07-red-bus.png" alt="Red Bus page" width="900" /></p>
 
### My Account
 
<p align="center"><img src="docs/screenshots/08-account.png" alt="Account page" width="900" /></p>
 
### Help and Contact
 
<p align="center"><img src="docs/screenshots/09-help.png" alt="Help page" width="900" /></p>
 
### Mobile view
 
<p align="center"><img src="docs/screenshots/10-mobile.png" alt="Mobile layout" width="320" /></p>
 
## How the Recommendation Works
 
```mermaid
flowchart TD
    A([Student picks From and a stop]) --> B{Stop chosen?}
    B -- No --> E[/Show error message/]
    B -- "Other (typed)" --> C[Find first stop containing the typed text]
    C -- Not found --> E
    B -- Yes --> D
    C -- Found --> D[Find every Point that serves the stop]
    D --> F{Any Point with seats left?}
    F -- Yes --> G[Winner = Point Service, Rs. 80]
    F -- No --> H{Does the Red Bus reach the stop?}
    H -- Yes --> I[Winner = Red Bus, Rs. 100]
    H -- No --> J[No ride available]
    G --> K{Student asked for Red Bus only?}
    K -- Yes and Red Bus works --> I
    K -- No --> L[Show result cards]
    I --> L
    L --> M[Request ticket button]
    M --> N[Ticket summary and seat count reduced]
```
 
**Red Bus planning (`redPlan`).** Route 9 is the only Red Bus that stops at FAST.
 
1. If Route 9 serves the stop, the plan is direct: *"Take Route 9 and get off at the stop."*
2. Otherwise the code looks for another route that serves the stop, finds the stop it **shares with Route 9** that is closest to the chosen stop, and builds a plan with one change-over.
3. If no route connects to Route 9, the app says so and recommends the Point Service.
 
## Tech Stack
 
| Layer | What is used |
| --- | --- |
| Structure | HTML5: `div`, `h1` to `h4`, `table`, `form` controls (`select`, `input`, `textarea`, `button`) and anchors |
| Styling | One shared stylesheet, `theme.css`: Flexbox layout, gradients, custom buttons and tables |
| Logic | Vanilla JavaScript in `Javacodee.js` using arrays, loops and DOM manipulation |
| Fonts | Poppins from Google Fonts, with Calibri and Arial fallbacks |
| Hosting | Any static host, such as GitHub Pages |
 
## Project Structure
 
```text
RouteMate/
├── index.html                  # Redirects to RouteMate.html (needed for GitHub Pages)
├── RouteMate.html              # Home page and ride finder
├── PointService.html           # All Point routes and the Point map link
├── RedBus.html                 # All Red Bus routes and the Red Bus map link
├── Account.html                # Account creation form
├── Help.html                   # Complaint form and sample ticket slip
├── assets/
│   ├── css/
│   │   └── theme.css           # Shared dark-purple theme for every page
│   ├── images/
│   │   ├── routemate-icon.svg  # Logo
│   │   ├── point-service-map.png
│   │   └── RouteMate sample slip.png
│   └── pdf/
│       └── RouteMate sample slip.pdf
├── javacode/
│   └── Javacodee.js            # All the application logic
├── docs/
│   └── screenshots/            # Images used in this README
├── LICENSE
└── README.md
```
 
## Getting Started
 
No installation is needed.
 
### Option 1: Open the file
 
```bash
git clone https://github.com/YOUR-USERNAME/RouteMate.git
cd RouteMate
```
 
Then double-click **`index.html`** (or `RouteMate.html`) to open it in your browser.
 
### Option 2: Run a local server (recommended)
 
```bash
# Python 3
python -m http.server 8000
 
# or Node.js
npx serve .
```
 
Visit **http://localhost:8000**.
 
> **Tip:** Use the exact file and folder names shown above. GitHub Pages runs on a case-sensitive server, so `Javacodee.js` and `javacodee.js` are different files there.
 
## Deploying with GitHub Pages
 
1. Push the project to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the **main** branch and the **/ (root)** folder, then click **Save**.
5. After a minute, your site is live at `https://YOUR-USERNAME.github.io/RouteMate/`.
 
## Code Walkthrough
 
All logic lives in [`javacode/Javacodee.js`](javacode/Javacodee.js).
 
### Data
 
| Variable | Purpose |
| --- | --- |
| `POINT_FARE`, `RED_FARE` | Flat fares, Rs. 80 and Rs. 100 |
| `points` | Each Point's `code`, `name`, `seats` and list of `stops` |
| `redRoutes` | Each Red Bus route's `code` and list of `stops` |
| `redStops` | Combined stop list of the Red Bus network |
| `allStops` | Every unique stop, built to fill the dropdown |
 
### Functions
 
| Function | What it does |
| --- | --- |
| `get(id)` | Short helper for `document.getElementById` |
| `clearAnswers()` | Clears old messages, cards and summaries before a new search |
| `fillDropdown()` | Merges, sorts and de-duplicates all stops, then fills the stop dropdown |
| `changeFrom()` | Shows the stop box and adjusts the label and "To: FAST University" line for the chosen direction |
| `toggleOther()` | Shows the text box only when **Other** is selected |
| `findRoute()` | **Main function.** Validates input, finds Points for the stop, checks seats, compares fares, applies the preference and renders the result |
| `redPlan(dest)` | Returns `{ ok, route, via }`: a direct Route 9 trip, or a trip with a change-over stop |
| `makeCard(title, isBest, body)` | Builds one result card, adding the badge and ticket button for the winner |
| `requestTicket()` | Builds the ticket summary and reduces the chosen Point's seats by one |
 
### Example: adding a new Point route
 
```js
{ code: "G11", name: "Gulistan-e-Jauhar to Tower", seats: 8,
  stops: ["Gulistan-e-Jauhar", "Johar Mor", "Karsaz", "FTC", "Tower"] }
```
 
Add it to the `points` array. The dropdown, the comparison and the ticket flow pick it up automatically.
 
## Customising the Data
 
- **Change fares:** edit `POINT_FARE` and `RED_FARE` at the top of `Javacodee.js`.
- **Change seats:** edit the `seats` value of any Point. `0` marks it as **FULL**.
- **Add stops or routes:** extend the `stops` arrays, and update the tables in `PointService.html` and `RedBus.html` to match.
- **Change the theme:** all colours are in `assets/css/theme.css`. The main purples are `#7c3aed`, `#4c1d95` and `#c4b5fd`.
 
## Known Limitations
 
- **Demo data.** Seat counts are sample numbers, not live data from the transport office.
- **No backend.** The Account and Help forms are front-end only and do not store or send anything. Ticket requests exist only on the page and reset on refresh.
- **Typed search.** *Other* matches the first stop whose name contains the typed text (alphabetically), which may not be the one the student meant.
- **Static fares.** Red Bus fares vary from Rs. 50 to Rs. 100 across the network, but the comparison uses the Rs. 100 fare to reach FAST.
 
## Roadmap
 
- [ ] Live seat availability from a backend or API
- [ ] Working login and account storage
- [ ] Email or SMS ticket confirmation
- [ ] Better typed search with suggestions and fuzzy matching
- [ ] Interactive map of Point and Red Bus routes
- [ ] Departure times and "next bus" countdown
- [ ] Urdu language support
- [ ] Dark/light theme toggle
 
## Team
 
Built as a group project at **FAST-NUCES, Karachi**.
 
| Member | Roll No. | Contribution |
| --- | --- | --- |
| **Syeda Aniqa Ahmed** | 26K-2056 | HTML and JavaScript |
| **Yasir Azeem Khan** | 26K-2048 | CSS, final report and reference images |
| **Muhammad Bilal** | 26K-2049 | HTML and JavaScript |
 
## License
 
Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.
 
---
 
<div align="center">
 
**RouteMate: Your Way To and From FAST** 🚌
 
If this project helped you, please give it a ⭐
 
</div>
 

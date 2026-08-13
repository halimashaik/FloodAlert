# FloodAlert – Citizen Disaster Management System

A web-based citizen disaster management system designed to help users monitor flood conditions, view flood-affected locations on an interactive map, submit flood reports, and access emergency and community support features.

## Demo Link

**Demo:** Not deployed yet.

> The project can currently be run locally. A live deployment link can be added here once the project is hosted using GitHub Pages, Netlify, Vercel, or another hosting platform.

## Table of Contents

- [Business Understanding](#business-understanding)
- [Data Understanding](#data-understanding)
- [Screenshots of Visualizations/Results](#screenshots-of-visualizationsresults)
- [Technologies](#technologies)
- [Setup](#setup)
- [Approach](#approach)
- [Status](#status)
- [Credits](#credits)

## Business Understanding

Floods can create serious risks for communities by affecting roads, homes, transportation, and access to essential services. During a flood emergency, people need timely information about affected areas and a simple way to communicate local conditions.

The goal of **FloodAlert** is to provide a single web interface where citizens can:

- View flood-related alerts and status updates.
- View flood locations on an interactive map.
- Find locations using a map search feature.
- See flood reports near their current location.
- Submit quick or detailed flood reports.
- Request emergency assistance.
- Access community and volunteer information.

The project was developed as a citizen-focused disaster management prototype, with an emphasis on making important flood information easy to access through an interactive and responsive interface.

## Data Understanding

The project uses a combination of location information, map data, and sample flood-report data.

### Data Sources

- **OpenStreetMap** is used as the map tile source through Leaflet.
- **Nominatim** is used for location search and geocoding.
- The browser's **Geolocation API** is used to obtain the user's current location when permission is granted.
- The current prototype contains sample flood reports with predefined coordinates, severity levels, and messages for locations such as Delhi, Mumbai, Chennai, Hyderabad, Kolkata, Bangalore, and Lucknow.

Each sample report contains information such as:

- Latitude and longitude
- Flood severity
- Flood/status message

The application calculates the distance between the user's location and the sample flood reports and displays reports within a 100 km radius.

### Future Data Enhancements

The current project is a front-end prototype and does not yet connect to a live flood-data or disaster-management backend. Future versions could integrate:

- Real-time flood and weather APIs
- Government disaster-management datasets
- A database for storing user-submitted reports
- Real-time notifications
- Verified crowdsourced reports
- Historical flood data for analysis and visualization

## Screenshots of Visualizations/Results

Screenshots can be added here to demonstrate the main features and results of the application.

### Main Dashboard

_Add a screenshot of the FloodAlert dashboard here._

```text
![FloodAlert Dashboard](screenshots/dashboard.png)
```

### Live Flood Map

_Add a screenshot showing the interactive flood map, markers, severity legend, and nearby reports._

```text
![Live Flood Map](screenshots/flood-map.png)
```

### Flood Reporting

_Add a screenshot of the quick/detailed flood reporting section here._

```text
![Flood Reporting](screenshots/flood-report.png)
```

### Login and Registration

_Add a screenshot of the login/registration interface here._

```text
![Login and Registration](screenshots/login.png)
```

## Technologies

### Frontend

- HTML5
- CSS3
- JavaScript
- Tailwind CSS
- Responsive design

### Maps and Location

- Leaflet.js
- OpenStreetMap
- Nominatim Geocoding API
- Browser Geolocation API

### UI Libraries

- Font Awesome
- Boxicons

## Setup

### Prerequisites

No package installation is required for the current front-end prototype. A modern web browser and a local web server are recommended.

### Run Locally

1. Clone the repository:

```bash
git clone https://github.com/halimashaik/FloodAlert.git
```

2. Open the project folder:

```bash
cd FloodAlert
```

3. Run the project using a local web server.

For example, if you use Visual Studio Code, you can use the **Live Server** extension and open `talentfarm.html`.

Alternatively, the HTML files can be opened directly in a browser, although using a local server is recommended for more consistent browser behavior.

### Main Files

- `talentfarm.html` – Main FloodAlert dashboard and application interface.
- `map.html` – Interactive flood map and nearby flood reports.
- `flog.html` – Login and registration interface.
- `style.css` – Styling for the login/registration interface.
- `script.js` – JavaScript used for the login/registration page and project configuration placeholder.

## Approach

The project was developed as a front-end disaster-management prototype using the following process:

1. **Problem Identification**  
   Identified the need for a simple citizen-facing interface for accessing flood information and reporting local flood conditions.

2. **Interface Design**  
   Designed a dashboard containing flood alerts, quick actions, an interactive map, status updates, reporting forms, community information, and volunteer features.

3. **Map Integration**  
   Integrated Leaflet.js with OpenStreetMap to display an interactive map and flood-related markers.

4. **Location Detection**  
   Used the browser Geolocation API to detect the user's approximate current location after permission is granted.

5. **Location Search**  
   Integrated Nominatim to allow users to search for locations and move the map to the selected location.

6. **Flood Report Visualization**  
   Added sample flood reports with severity levels represented using different marker colors:
   - Red – Severe flooding
   - Orange – Moderate flooding
   - Green – Safe area

7. **Distance Calculation**  
   Implemented a geographic distance calculation to identify and display sample flood reports located within 100 km of the user's current location.

8. **Citizen Reporting Features**  
   Added quick-report and detailed-report interfaces for reporting flood conditions.

9. **Emergency and Community Features**  
   Added interface elements for emergency assistance, community participation, volunteer opportunities, and flood alerts.

10. **Testing and Interaction**  
    Tested navigation, map interaction, location search, report forms, alerts, and responsive interface behavior in the browser.

## Status

**Status: Completed – Front-End Prototype**

The core front-end interface and interactive prototype have been developed.

### Planned Improvements

- Connect the application to a backend and database.
- Store and retrieve user-submitted flood reports.
- Replace sample flood reports with verified real-time data.
- Add authentication and secure user accounts.
- Integrate real-time weather and flood APIs.
- Implement actual SMS/email emergency notifications.
- Add an administrator dashboard for verifying and managing reports.

## Credits

- **OpenStreetMap** – Map data and map tiles.
- **Leaflet.js** – Interactive map functionality.
- **Nominatim** – Location search and geocoding.
- **Tailwind CSS** – Utility-first styling.
- **Font Awesome** – Icons used throughout the application.
- **Boxicons** – Icons used in the login/registration interface.

This project was developed as a learning and portfolio project focused on web development and citizen-oriented disaster management.

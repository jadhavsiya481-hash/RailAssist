# RailAssist

**An Intelligent Indoor Railway Station Navigation and Passenger Assistance System**

> **Project status: planning and initial setup.** 

---

## About the project

RailAssist is a responsive website that helps railway passengers find their way inside **Amravati–Badnera Railway Station, Maharashtra, India**, and use important passenger assistance services from one place.

It will offer an interactive station map, indoor route guidance, train and platform information, accessibility assistance, QR-based location updates and emergency reporting. It works in desktop and mobile browsers.

The website has two portals:

- **Passenger Portal** for passengers who need navigation and assistance.
- **Admin Portal** for authorised administrators who manage station information, paths, trains, alerts and emergency reports.

## Objectives

- Make indoor railway station navigation easier.
- Help passengers locate platforms and important facilities.
- Calculate suitable routes with the **A\*** pathfinding algorithm.
- Provide wheelchair-friendly and avoid-stairs route options.
- Display train and platform information.
- Support QR-based indoor location updates.
- Provide emergency reporting.
- Let administrators manage station information.
- Support English, Hindi and Marathi.

## Planned features

### Passenger Portal

1. Registration and login
2. Profile management
3. Station information
4. Interactive indoor station map
5. Search for platforms and facilities
6. Source and destination selection
7. A* shortest-path navigation
8. Distance and estimated walking time
9. Turn-by-turn route instructions
10. Current location indicator
11. Wheelchair-friendly route options
12. Lift, ramp and accessible facility information
13. Train information and platform details
14. Platform change and delay alerts
15. QR checkpoint-based indoor location updates
16. Outdoor location support where available
17. Nearest facility finder
18. Catch My Train assistance
19. Route recalculation for blocked paths
20. Emergency reporting
21. English, Hindi and Marathi language support
22. Voice guidance and passenger notifications

### Admin Portal

1. Secure administrator login
2. Admin dashboard
3. Station and platform management
4. Indoor map management
5. Navigation node and path management
6. Block and unblock walking paths
7. Train information management
8. Platform alert management
9. Emergency report management
10. Accessibility information management
11. Passenger management
12. Navigation history
13. Popular route reports
14. Usage analytics
15. Admin activity records

### Advanced features (optional, depending on data and feasibility)

- Passenger assistance (AI-based or a simple help bot)
- Crowd-aware route suggestions
- Offline station map support
- Real-time platform notifications

## Technology stack

| Component | Technology |
| --- | --- |
| Language | Python |
| Web framework | Django |
| Frontend | HTML, CSS, Bootstrap, JavaScript |
| Database | MongoDB Atlas (PyMongo) |
| Login accounts | Django authentication |
| Interactive map | Leaflet (custom station floor plan) |
| Pathfinding | A* algorithm |
| Charts and analytics | Plotly |
| Real-time updates | Page refresh first; Django Channels if time allows |
| Version control | Git and GitHub |

## Planned project structure

```text
RailAssist/
├── config/          website settings
├── core/            shared code: database connection, audit log, seed data, translations
├── passenger/       registration, login, profile, passenger site
├── navigation/      station map, A* algorithm, routes, directions
├── assistance/      trains, QR codes, location, notifications, Catch My Train
├── administration/  admin pages for station, map, paths, trains, alerts, users
├── emergency/       emergency reporting
├── analytics/       reports and charts
├── station_data/    station map information (JSON)
├── templates/       shared HTML layout
├── static/          styles, images, browser scripts
├── tests/           automated tests
└── docs/            project documents
```

The structure may change during development.

## Team

| Member | Module | Responsibility |
| --- | --- | --- |
| Member 1 (name) | Passenger Portal | Login, registration, profile, passenger website |
| Member 2 (name) | Navigation | Station map, A* algorithm, route guidance |
| Member 3 (name) | Passenger Assistance | Train information, QR, location, notifications |
| Member 4 (name) | Admin Portal | Station, map, platform, train and alert management |
| Member 5 (name) | Emergency and Analytics | Emergency reporting, reports, analytics, integration |

Guide: (name of project guide)
Institute: (name of institute)

## Development plan

1. Project setup and website interface
2. Passenger and administrator authentication
3. Database connection and station data
4. Amravati–Badnera station map
5. A* indoor navigation
6. Train information and passenger assistance
7. QR and location features
8. Emergency reporting and notifications
9. Admin management and analytics
10. Testing, integration and deployment

## Important limitations

- The station map must be based on verified station information. Any unverified layout will be labelled as demonstration data.
- QR checkpoints update the passenger's **last known** indoor location. This is not continuous indoor tracking.
- Browser GPS may help outdoors but is not reliable indoors.
- Live train status needs an authorised railway data source. Until one is available, train details are entered by an administrator.
- Emergency reports are visible to the application administrators only. They do not contact railway authorities, police or ambulance services. In a real emergency, call **112** or ask station staff.
- Advanced features will be tested before they are described as working.

## Contributing (team members)

- Work only in your own module's folders.
- Create a branch for each task, and merge into `main` through a pull request.

---

*RailAssist: making railway station navigation easier.*

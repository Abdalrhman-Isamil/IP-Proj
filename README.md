# ZAGBest

**A movie discovery web app built with plain HTML, CSS and JavaScript.**

Browse 16 movies and series, search and filter them, open full details, follow a director or an actor to their profile, and keep a personal watchlist that stays saved in the browser.

No frameworks. No backend. No build step.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![No dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)

---

## How it works

The whole project in one picture: the visitor enters from one of four points, every page loads only the script it needs, and each script reads from the data layer.

![ZAGBest application flow](assets/flow-diagram.png)

Two layers, no more:

**Data layer**
- `data.js` holds the 16 titles
- `people.js` holds the 27 people

**Page layer**
- `index.js` renders the catalogue
- `filters.js` handles search, type and genre filtering
- `details.js` renders a single title and links to its people
- `person.js` renders a person's profile and their known works
- `watchlist.js` reads and writes the saved list in `localStorage`
- `login.js` validates the sign-in form

---

## Features

### Catalogue

Every title is rendered on the home page from the data layer, with poster, year, type and rating.

![Catalogue](assets/catalogue.png)

### Search and filtering

Titles are filtered live as the user types, and by type and genre, without reloading the page.

![Search and filtering](assets/search.png)

![Filtering by series](assets/filter-series.png)

### Title details

Each title has its own page built from the query string, with the story, the duration, and a clickable director and cast.

![Title details](assets/details.png)

### Person profiles

Following a director or an actor opens their profile: photo, role, bio and the works they are known for.

![Person profile](assets/person.png)

### Watchlist

Titles saved by the user are stored in `localStorage` under the key `watchlist`, so the list survives a reload and a return visit. The count is shown in the navigation.

![Watchlist](assets/watchlist.png)

### Sign in with validation

The sign-in form is validated entirely on the client.

![Login](assets/login.png)

![Validation error](assets/login-validation.png)

---

## Pages

| Page | File | What it does |
| --- | --- | --- |
| Catalogue | `index.html` | Lists all 16 titles with search and filters |
| Title details | `details.html?id=` | One title, with director and cast links |
| Person profile | `person.html?name=` | One person and the works they are known for |
| Watchlist | `watchlist.html` | The titles the visitor saved |
| Login | `login.html` | Sign-in form with client-side validation |

## Project structure

```
FCI_web_project-/
├── index.html
├── details.html
├── person.html
├── watchlist.html
├── login.html
├── css/
│   ├── styling
│   ├── details
│   └── login
├── js/
│   ├── data.js
│   ├── people.js
│   ├── index.js
│   ├── filters.js
│   ├── details.js
│   ├── person.js
│   ├── watchlist.js
│   └── login.js
└── images/
    ├── 16 posters
    └── 27 people photos
```

## Tech stack

| Layer | Used |
| --- | --- |
| Markup | HTML5 |
| Styling | CSS3 |
| Behaviour | Vanilla JavaScript (ES6) |
| Storage | Browser `localStorage` |

## Getting started

```bash
git clone https://github.com/abdelrhmanzakria62/FCI_web_project-.git
cd FCI_web_project-
```

Open `index.html` in your browser, or visit the live site:
[https://abdelrhmanzakria62.github.io/FCI_web_project-/](https://abdalrhman-isamil.github.io/IP-Proj/)

Nothing to install. Nothing to build.

## Team

| Member | Area | Files |
| --- | --- | --- |
| Aisha | UI and main page | `index.html`, `css/styling.css`, navbar |
| Aida | Data, filters and search | `js/data.js`, `js/index.js`, `js/filters.js` |
| Suhaib | Details page | `details.html`, `css/details.css`, `js/details.js` |
| Taha | People system (actors and directors) | `person.html`, `js/people.js`, `js/person.js`, images |
| Abdelrahman Ismail | Watchlist system | `watchlist.html`, `js/watchlist.js` |
| Abdelrahman Zakaria | Login and authentication | `login.html`, `css/login.css`, `js/login.js` |

## Rights

© 2026 Abdelrahman Ismail and team. Built for the web development course at the Faculty of Computers and Information, Zagazig University. All rights reserved.

# Cinema

![Cinema live site](https://github.com/user-attachments/assets/a9564d6e-6f1f-425b-b306-e46d92054d02)

**Live demo:** https://cenima-orcin.vercel.app

A movie and TV browser built with React and the TMDB API.


## What works

- **Movie** page (the home route) and **TV** page, each loading a list from TMDB
- Search box in the navbar: typing switches the list from "discover" to TMDB search results
- Click a movie to open a details popup: poster, title, overview, release date, rating, vote count, language, popularity and runtime
- Online/offline indicator at the bottom of the page
- Loading spinner while data loads, and a 404 page for unknown routes
- Page titles set with React Helmet

## Stack

- React 18 (Create React App / react-scripts 5)
- React Router 6
- Axios
- Bootstrap 5 and React Bootstrap
- React Slick, Font Awesome, React Spinners, React Detect Offline

## Run locally

```bash
git clone https://github.com/mohammedhany01/Cinema.git
cd Cinema
npm install
npm start
```

Open http://localhost:3000.

Other scripts: `npm run build`, `npm test`.

## Project structure

```
src/component/
  Movie/    movie list and details popup trigger
  Tv/       TV list
  Details/  details popup
  Nav/      navbar and search input
  layout/   page layout
  Home/     trending page component (not routed in App.jsx)
src/context/Context.jsx   shared search text
```

## API key

The TMDB key is not in the code. Locally it is read from `.env` (`REACT_APP_TMDB_API_KEY`, copy `.env.example`), and in production from the Vercel environment variable with the same name.

## Known issues

- The `Home` component exists but is not used by any route.

## Data

Movie data comes from [The Movie Database (TMDB)](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.

## Author

Mohammed Hany (Zerox) - https://github.com/mohammedhany01

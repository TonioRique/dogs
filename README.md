# Dogs

A social network for dog photos, built with React. The interface is in Portuguese.

**Live demo: https://toniorique.github.io/dogs/**

> This is a course project from [Origamid](https://www.origamid.com/), and it uses the API provided by the course.

![Photo feed](docs/feed.jpg)

![Photo details with comments](docs/photo.jpg)

## Features

- Photo feed with infinite scroll, and a modal with details and comments
- Sign up, login and password recovery, with the session kept between visits
- Protected account area: post and delete photos, see view statistics in charts
- Public profiles and a page for each photo

## Stack

React 18, React Router 6, Context API, custom hooks, CSS Modules, Victory (charts) and Vite.

## Running locally

```bash
npm install
npm run dev
```

Every push to `main` is built and published to GitHub Pages by GitHub Actions.

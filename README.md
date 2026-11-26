# Calendar

A monthly calendar web app built for a Web Development course at Chiang Mai University (Oct 2025).

**Live demo:** [calender-26db5.web.app](https://calender-26db5.web.app)

## Features

- Add, edit, and delete events, with optional start and end times
- Month and year picker, plus a "Jump to Today" button
- A list of every scheduled event
- Real-time sync: changes appear in every open browser instantly through Firestore listeners

## Tech

HTML, CSS, JavaScript, jQuery, Firebase Firestore, and Firebase Hosting

## Running locally

The app is plain static files in `public/`. With the [Firebase CLI](https://firebase.google.com/docs/cli) installed:

```
firebase serve
```

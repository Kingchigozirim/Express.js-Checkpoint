# Express Checkpoint App

A simple Express web application with three pages and working-hours middleware.

## Pages
- Home
- Our Services
- Contact us

## Features
- Navigation bar on each page
- Middleware enforces access only Monday through Friday, 9:00 to 17:00
- Pure CSS styling with no external frameworks
- EJS templates for reusable page content

## Project Structure
- `server.js` - Express server, middleware, and route handling
- `views/` - EJS page templates and shared navbar partial
- `public/css/styles.css` - styling for the pages

## Run the app
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the server:
   ```bash
   npm start
   ```
3. Open `http://localhost:3000` in your browser.

## How it works
- Requests are checked by `workingHoursMiddleware` before any page renders.
- If the request time is outside Monday–Friday, 9:00–17:00, the app shows the `closed` page.
- Valid routes render pages with a shared navbar so navigation is consistent across the site.

## Notes
- Use the navbar links to switch between Home, Our Services, and Contact us.
- The app also includes a friendly 404 page for invalid URLs.

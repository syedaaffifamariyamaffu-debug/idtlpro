# BlueDesk — Cyber Café Management System

A responsive cyber café management web app designed as an Innovation and Design Thinking (IDT) project. It includes a dashboard, computer inventory, customer directory, bookings, live sessions, billing, reports and café settings.

## Features

- Dashboard with computer status, revenue summary and recent activity.
- Add, edit and delete computers and customers.
- Booking creation with overlap validation for the same computer and date.
- Start and end sessions, track elapsed time and calculate charges from the hourly rate.
- Generate invoices, mark payments paid/pending and print invoices.
- Seven-day revenue chart, usage statistics and computer utilisation summary.
- Export/import a JSON backup and export invoice records as CSV.
- Responsive layout for desktop, tablet and mobile.

## Run in Visual Studio Code

### Option 1 — easiest
1. Extract the project ZIP.
2. Open the `Cyber-Cafe-Management` folder in Visual Studio Code.
3. Open `index.html` in a browser. You can use the **Live Server** VS Code extension for automatic reloads.

### Option 2 — Node.js local server
1. Install Node.js 18 or newer.
2. Open the project folder in the VS Code terminal.
3. Run:

   ```bash
   npm start
   ```

4. Visit `http://localhost:3000`.

No npm packages are required.

## Data storage and backup

The app stores data in the browser's `localStorage`. Data remains after refreshes and browser restarts in the same browser profile. It is not shared between different browsers or computers. Use **Settings → Data backup → Download backup** regularly. Use **Restore backup** to import a previously downloaded JSON file.

## Important notes for project demonstration

- A session is charged by actual elapsed minutes using the hourly rate set in Settings. A minimum of one minute is billed.
- Bookings are checked for overlapping time ranges on the same computer and date.
- This is a local-first prototype, not a multi-user production system. It does not include login/authentication, cloud sync, server-side database storage, payment gateway integration or access control. For a real café deployment, move persistence to a server database (such as SQLite) and add authentication and backups.
- Google Fonts are used when internet access is available; system fallbacks are provided.

## Project structure

```text
Cyber-Cafe-Management/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   └── images/
├── server.js
├── package.json
└── README.md
```

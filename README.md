# ScholarPath — Scholarship Eligibility Checker

A responsive, front-end demonstration website built with HTML, CSS and vanilla JavaScript.

## Run locally
1. Extract the ZIP file.
2. Open the `Scholarship_Eligibility_Checker` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. No npm install, database, login or API key is required.

## Features
- Responsive, official-style student portal interface
- Student profile form (education level, year, state, category, income and marks)
- Instant matching against a small editable sample catalogue
- Search and category filters
- Clear explanation that matches are indicative only
- No collection or transmission of entered student details; matching happens in the browser

## Important: sample data only
The catalogue in `app.js` is deliberately illustrative. It is NOT a live list of current scholarships and must not be presented as official eligibility advice. Before using this for a real project, verify every scheme's current name, official application URL, income/marks rules, eligible courses, deadlines and documents from the responsible government or institution. Add source links and a “last verified” date for each entry.

## Customise
- Edit the `scholarships` array near the top of `app.js` to add verified schemes.
- Each record uses `name`, `type`, `levels`, `maxIncome`, optional `minMarks`, optional `categories`, and optional `state`.
- Add additional form fields and matching rules in `index.html` and `app.js` as needed.

## Publish
This is a static site. You can publish the extracted project using GitHub Pages, Netlify or another static hosting provider. Upload the project files (not the ZIP itself, unless the host supports ZIP deployment). No `node_modules` folder is needed.

## Disclaimer
ScholarPath is an independent demo project and is not affiliated with the National Scholarship Portal, Karnataka SSP, or any government authority. Final eligibility is determined by the official scheme authority.

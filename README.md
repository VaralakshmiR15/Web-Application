# SideQuest

SideQuest helps students find practical, low-cost side hustles that fit their weekly availability and existing skills. It is a dependency-free, static web app built with HTML, CSS, and JavaScript.

## Features

- Match side hustle ideas to selected skills and free hours per week.
- Show a skill-match score, typical time commitment, approximate startup cost, and a suggested first step.
- Responsive layout for desktop and mobile.
- Clear guidance when no skills are selected or no close matches are found.

## Run locally

No package installation or build step is required.

1. Clone the repository.
2. From the project root, start a local static server:

   ```sh
   python3 -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000).

You can also open `index.html` directly in a browser, though serving it locally more closely matches deployment.

## Environment variables

The app runs entirely in the browser and does not currently require environment variables, API keys, or a backend. `.env.example` is included as a placeholder for future configuration; never put secrets in frontend code or commit a real `.env` file.

## Deploy with GitHub Pages

In the repository's **Settings → Pages**, choose **Deploy from a branch**, select `main` and the `/ (root)` folder, then save. GitHub Pages will publish `index.html` at the repository's Pages URL.

## Matching notes

Recommendations are based on overlap between selected skills and each idea's listed skills, filtered by weekly hours. Cost ranges and earning opportunities are illustrative starting points, not guarantees; actual costs and demand vary by location and experience.

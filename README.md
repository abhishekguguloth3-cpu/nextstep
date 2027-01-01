# Nextstep

A small, responsive student exploration app for practical work and income paths: starting a business, freelancing, self-branding, buying and selling goods, building digital projects, containers and Kubernetes, and community work. It includes guided path details, short exercises, a changing-interests activity, a local saved plan, and curated external learning resources.

## Run it in VS Code

1. Open this folder in Visual Studio Code.
2. Install the **Live Server** extension if it is not already installed.
3. Right-click `index.html` and choose **Open with Live Server**.
4. The app opens in your browser. Save files in VS Code and refresh if needed.

No package install, build step, API key, or account is required. You can also open `index.html` directly in a browser, though Live Server is more convenient while editing.

## Project files

- `index.html` — page structure and resource links
- `styles.css` — responsive layout and visual styles
- `app.js` — path content, exercises, dialogs, and browser-local saved plan

The saved plan uses browser `localStorage` on the current device. Exercises are not recorded or sent anywhere. External learning links need an internet connection and may have their own terms, pricing, or regional availability.

## Adapt the app

Edit the `paths` and `exercises` data in `app.js` to add or revise routes and workshops. Update the resource cards in `index.html` and the dynamically added cards in `app.js` to match the services and learning programs relevant to your audience. Review local age, business, payment, and education rules before presenting any route as formal advice.

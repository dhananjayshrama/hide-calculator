# Hidden Calculator

Hidden Calculator is a mobile and web app that looks and works like a normal calculator, with a private vault for images and videos. It is built with React and Vite and packaged for Android with Capacitor.

## Overview

The app opens as a simple calculator. Type your secret code and press `=` to open the vault. Data is stored on the device, so it works without an internet connection.

## Features

- Working calculator with standard operations
- Secret code to open the private vault
- Hide images and videos inside the app
- Select, unhide or delete several files at once
- Local data storage using IndexedDB
- Unhidden files are saved to Documents/Unhidden on Android
- Runs in the browser and as an Android app
- Docker support for the web version
- Automatic APK build with GitHub Actions

## Important Notes

- Hidden files are **not encrypted**. They are only kept inside the app's storage.
- Uninstalling the app or clearing its data deletes the vault. Unhide your files first.
- Hiding a file makes a copy. Delete the original from your gallery yourself.
- Change the default secret code in `src/Calculator.jsx` (`SECRET`).

## Planned Features

- In-app chat
- PIN change and reset
- Backup and restore of saved data
- Dark and light theme
- Calculation history

## Tech Stack

- React 19
- Vite
- CSS
- Capacitor (Android, Core, Filesystem)
- IndexedDB
- Docker and Nginx
- GitHub Actions

## Getting Started

Requirements: Node.js 22 or newer and npm.

```bash
git clone https://github.com/dhananjayshrama/hide-calculator.git
cd hide-calculator
npm install
npm run dev
```

Open the address shown in the terminal, usually http://localhost:5173.

## Scripts

```bash
npm run dev       # start the development server
npm run build     # create the production build in the dist folder
npm run preview   # preview the production build
npm run lint      # check the code with oxlint
```

## Change the App Icon

Put `icon-foreground.png` and `icon-background.png` (1024x1024) in the `assets` folder, then run:

```bash
npx capacitor-assets generate --android
```

Commit and push the changed `android` folder.

## Download the APK from GitHub

1. Open the Actions tab of the repository.
2. Open the latest Build APK run.
3. Download app-debug-apk from the Artifacts section.
4. Unzip it and install app-debug.apk on your phone.

## Build the APK Locally

Requirements: Android Studio.

```bash
npm run build
npx cap sync android
npx cap open android
```

In Android Studio, choose Build, then Build Bundle(s) / APK(s), then Build APK(s).

The file is created at `android/app/build/outputs/apk/debug/app-debug.apk`.

## Run with Docker

Docker runs the web version only.

```bash
docker build -t hidden-calculator .
docker run -p 8080:80 hidden-calculator
```

Or with Docker Compose:

```bash
docker compose up --build
docker compose down
```

Open http://localhost:8080 in your browser.

## Project Structure

```
hide-calculator
  android/                  Capacitor Android project
  assets/                   App icon images
  src/                      React source code
  dist/                     Production build output
  capacitor.config.json     Capacitor settings
  Dockerfile                Docker image for the web app
  docker-compose.yml        Docker Compose setup
  vite.config.js            Vite settings
  package.json              Dependencies and scripts
```

## Contributing

1. Fork the repository.
2. Create a branch for your change.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request.

## Author

Dhananjay Sharma  
GitHub: https://github.com/dhananjayshrama
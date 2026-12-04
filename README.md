# Hidden Calculator

Hidden Calculator is a mobile and web app that looks and works like a normal calculator. It is built with React and Vite and packaged for Android with Capacitor.

## Overview

The app opens as a simple calculator. Data is stored on the device, so it works without an internet connection.

## Features

Working calculator with standard operations
Local data storage on the device using IndexedDB
File access on Android using the Capacitor Filesystem plugin
Responsive interface styled with Tailwind CSS
Runs in the browser and as an Android app
Docker support for running the web version
Automatic APK build with GitHub Actions

## Planned Features

In app chat
PIN change and reset
Backup and restore of saved data
Dark and light theme
Calculation history

## Tech Stack

React 19
Vite
Tailwind CSS
Capacitor (Android, Core, Filesystem)
idb-keyval
Docker and Nginx
GitHub Actions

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

## Build the Android APK

Requirements: Android Studio.

```bash
npm run build
npx cap sync android
npx cap open android
```

In Android Studio, choose Build, then Build Bundle(s) / APK(s), then Build APK(s).

The file is created at:

```
android/app/build/outputs/apk/debug/app-debug.apk
```

## Download the APK from GitHub

The project includes a GitHub Actions workflow that builds the APK in the cloud.

1. Open the Actions tab of the repository.
2. Open the latest Build APK run.
3. Download app-debug-apk from the Artifacts section.
4. Unzip it and install app-debug.apk on your phone.

## Run with Docker

Docker runs the web version of the app. It does not build the Android APK.

Build and run:

```bash
docker build -t hidden-calculator .
docker run -p 8080:80 hidden-calculator
```

Open http://localhost:8080 in your browser.

Run with Docker Compose:

```bash
docker compose up --build
```

Stop the container:

```bash
docker compose down
```

## Project Structure

```
hide-calculator
  android/                  Capacitor Android project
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

## License

Add your license here, for example MIT.

## Author

Dhananjay Sharma
GitHub: https://github.com/dhananjayshrama


# Stage 1: build the web app
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: serve the build with Nginx
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

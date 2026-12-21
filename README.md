# Appium Mobile Automation Framework
A mobile browser test automation project built with Appium 3, WebdriverIO, JavaScript, and UiAutomator2.

**Project status:** In Progress

## Tech Stack
- JavaScript (Node.js)
- Appium 3
- WebdriverIO 10
- UiAutomator2
- Mocha
- Chrome on Android

## Current Scope
Automating browser-based scenarios on a physical Android device using Chrome.

The project includes Page Object Model (POM), reusable page objects, and an end-to-end login test.

This is mobile browser automation, not native Android application automation.

## Prerequisites
- Node.js and npm
- Java Development Kit (JDK)
- Android SDK and ADB
- Appium 3
- Android device with USB debugging enabled
- Google Chrome installed on the device

## Installation
Clone the repository:

    git clone https://github.com/Ali-Ennadafy/Appium-Mobile-Automation-Framework.git
    cd Appium-Mobile-Automation-Framework
    npm install

## Environment Configuration
Create a local .env file from .env.example:

    Copy-Item .env.example .env

Set your Android device UDID in .env:

    ANDROID_UDID=your_android_device_udid

Find your device UDID using adb devices.
The .env file is excluded from Git and should never be committed.

## Running Tests
Run the test suite:

    npm test

## Project Structure

    test/
      pageobjects/
        login.page.js
        page.js
        secure.page.js
      specs/
        test.e2e.js
    .env.example
    .gitignore
    package.json
    package-lock.json
    README.md
    wdio.conf.js

## Roadmap
- [x] Initial project setup
- [x] Appium and UiAutomator2 configuration
- [x] Initial Page Object Model structure
- [ ] Validate test execution on a physical Android device
- [ ] Expand mobile browser test coverage
- [ ] Add test reporting and CI integration
- [ ] Explore native Android application automation

## Author
Ali Ennadafy
GitHub: https://github.com/Ali-Ennadafy



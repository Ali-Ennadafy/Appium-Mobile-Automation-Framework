# Native Android Test Automation Framework

A QA automation portfolio project for native Android apps, built with Appium, WebdriverIO, and JavaScript. The project focuses on reproducible app state, reliable UI synchronization, and actionable failure diagnostics.

**Status:** Discovery and technical feasibility complete. V1 framework implementation is in progress.

## Target App and Device

| Item | Baseline |
|---|---|
| Application | Sauce Labs My Demo App Android v2.3.0 |
| APK | `mda-2.3.0-27.apk` |
| Device | Physical Xiaomi Redmi Note 9S |
| OS | Android 10 (API 29) |
| Stack | JavaScript, Appium 3, WebdriverIO, UiAutomator2, Mocha |
| Device tooling | Android SDK, ADB |

## V1 Scope

V1 focuses on native Android regression coverage for:

- Authentication, logout, and supported negative login scenarios.
- Product catalog, product details, and quantity selection.
- Cart updates, item removal, empty state, and price calculations.
- Simulated checkout, from shipping details to order confirmation.
- App state preparation, synchronization, and failure diagnostics.

The baseline is one physical Android device. iOS, mobile browsers, and real payment transactions are outside the V1 scope.

## Milestone 01 — Discovery and Technical Feasibility

**Decision: GO for V1 on the baseline device.**

| Measure | Result |
|---|---:|
| Technical milestones | 10/10 passed |
| Functional feasibility checks | 35/35 passed |
| Authentication | 7/7 passed |
| Product catalog and details | 9/9 passed |
| Shopping cart | 10/10 passed |
| Checkout | 9/9 passed |
| Representative cart runs | 3/3 passed without automatic retries |
| Mean duration of those three runs | 19.02 seconds |

The checks were performed as feasibility probes. The three repeatability runs covered one representative cart scenario on the baseline device. They establish an initial baseline for V1 implementation.

### Findings That Guide V1

| Finding | Planned framework response |
|---|---|
| The app reuses resource IDs across screens. | Scope locators to the relevant screen or component and check the destination screen explicitly. |
| UI transitions and dialogs can briefly obscure the expected elements. | Wait for observable screen conditions and handle confirmation dialogs explicitly. |
| App state can carry over across scenarios. | Prepare and verify the expected login and cart state before each relevant test. |
| The device intermittently disconnected from ADB. | Check device availability before execution and capture diagnostics when the session fails. |

## Local Setup

Prerequisites: Node.js and npm, a JDK, Android SDK Platform-Tools, and a physical Android device with USB debugging enabled. Use a USB data cable and authorize the computer on the device when prompted.

```powershell
git clone https://github.com/Ali-Ennadafy/Appium-Mobile-Automation-Framework.git
cd Appium-Mobile-Automation-Framework
npm.cmd ci
Copy-Item .env.example .env
adb devices -l
```

Set `ANDROID_UDID` in `.env` to the serial shown by ADB. The device should appear with status `device`.

```dotenv
ANDROID_UDID=your_android_device_udid
```

Keep `.env` out of version control. The pinned APK is available from the [Sauce Labs v2.3.0 release](https://github.com/saucelabs/my-demo-app-android/releases/tag/2.3.0).

### Running Tests

The native V1 runner and its execution instructions are part of the implementation roadmap. The current native Android results are documented in the feasibility assessment. Any browser-based specs remaining in the repository are from the initial mobile Chrome prototype.

## Documentation

- [Project Overview](docs/01-Project-Discovery/Project-Overview.md) — problem statement, scope, and success criteria.
- [Technical Feasibility Assessment](docs/01-Project-Discovery/Technical-Feasibility.md) — validation results, findings, risks, and the V1 decision.

## Roadmap

- [x] Project discovery and technical feasibility.
- [ ] Requirements engineering, risk analysis, and test strategy.
- [ ] Native WebdriverIO configuration and the first runnable smoke tests.
- [ ] Reusable screen objects, test data, and app state setup.
- [ ] Regression coverage, failure diagnostics, and repeatability validation.

## Author

[Ali Ennadafy](https://github.com/Ali-Ennadafy)
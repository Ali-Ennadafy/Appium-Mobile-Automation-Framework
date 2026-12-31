# Native Android Test Automation Framework

A QA automation portfolio project for native Android applications using Appium,
WebdriverIO, and JavaScript. V1 focuses on reproducible app state, reliable UI
synchronization, and actionable failure diagnostics.

**Status:** Project discovery and technical feasibility complete. V1 approved for
the baseline device.

## Test Environment

| Item | Baseline |
|---|---|
| Application | Sauce Labs My Demo App Android v2.3.0 |
| APK | `mda-2.3.0-27.apk` |
| Device | Physical Xiaomi Redmi Note 9S |
| OS | Android 10 (API 29) |
| Automation stack | JavaScript, Appium 3, WebdriverIO, UiAutomator2, Mocha |
| Device tooling | Android SDK and ADB |

## V1 Scope

- Authentication, logout, and supported negative login scenarios.
- Product catalog, product details, and quantity selection.
- Cart updates, item removal, empty cart, and price calculations.
- Simulated checkout from shipping details to order confirmation.
- App state preparation, condition-based waits, and failure diagnostics.

V1 targets a single physical Android device. iOS, mobile browser automation,
and real payment transactions are outside the V1 scope.

## Milestone 01 — Project Discovery & Technical Feasibility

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
| Mean duration of the three cart runs | 19.02 seconds |

The functional checks were performed through proof-of-concept probes. The three
repeatability runs covered one cart scenario on one device and provide an initial
baseline for implementation.

### Findings That Guide V1

| Finding | Planned response |
|---|---|
| Resource IDs are reused across screens. | Scope locators and verify the destination screen explicitly. |
| UI transitions and dialogs affect element availability. | Wait for observable screen conditions and handle dialogs explicitly. |
| Authentication and cart state can carry over between scenarios. | Prepare and verify the required app state before each relevant test. |
| ADB connectivity was intermittent. | Verify device availability before runs and capture session failures. |

## Documentation

- [Project Overview](docs/01-Project-Discovery/Project-Overview.md)
- [Technical Feasibility Assessment](docs/01-Project-Discovery/Technical-Feasibility.md)

## Roadmap

- [x] Project discovery and technical feasibility.
- [ ] Requirements engineering, risk analysis, and test strategy.
- [ ] Native WebdriverIO runner and first executable smoke test.
- [ ] Reusable screen objects and app state setup.
- [ ] Regression coverage, failure diagnostics, and repeatability validation.

Native test setup and execution instructions will be added with the first runnable
V1 smoke test.

## Author

[Ali Ennadafy](https://github.com/Ali-Ennadafy)
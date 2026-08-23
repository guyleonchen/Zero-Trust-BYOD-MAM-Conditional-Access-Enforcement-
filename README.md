# Zero Trust BYOD with MAM and Conditional Access

## Microsoft Intune App Protection for Unmanaged iOS

A hands-on Microsoft lab demonstrating how organisational data can be protected on a personally owned iPhone without full device enrolment.

> **Lab environment:** This project was completed independently in a personal Microsoft lab. All identities, devices and configuration details are lab data.

## Project Summary

| Area | Implementation |
|---|---|
| Business requirement | Protect Microsoft 365 data on unmanaged mobile devices |
| Management approach | Mobile Application Management without enrolment |
| Protected application | Microsoft Outlook for iOS |
| Access control | Microsoft Entra Conditional Access |
| Data controls | PIN, copy/paste and managed-app restrictions |

## Architecture

```mermaid
flowchart TD
    A["Unmanaged iPhone"] --> B["Microsoft Outlook"]
    B --> C["Conditional Access"]
    C --> D["Require app protection"]
    D --> E["Intune MAM policy"]
    E --> F["Protected organisational data"]
    A --> G["Unmanaged browser or app"]
    G --> H["Access blocked"]
```

## Scenario

Users may need secure access to organisational email from personally owned devices. This project tested whether Intune App Protection Policies and Conditional Access could protect work data without enrolling or fully managing the device.

## What I Implemented

### Intune App Protection

- Created an iOS App Protection Policy for Outlook
- Required an application PIN
- Restricted copy and paste outside managed applications
- Restricted organisational data transfer to unmanaged applications
- Applied managed-app data protection controls

### Conditional Access

- Created a policy requiring an approved client application and app protection
- Targeted Microsoft 365 access
- Tested access through Outlook on an unmanaged iPhone
- Attempted access through Safari and unmanaged paths

### User Validation

- Confirmed protected Outlook access after policy requirements were met
- Tested PIN enforcement
- Tested copy/paste and data-sharing restrictions
- Confirmed unmanaged browser access was blocked

## Validation Results

| Test | Expected result | Observed result |
|---|---|---|
| Access through protected Outlook app | Access allowed after policy requirements | Allowed |
| Access through Safari | Access blocked | Blocked |
| Copy organisational data to unmanaged app | Transfer prevented | Prevented |
| Open protected data | Application PIN required | PIN enforced |

## Outcome

The lab validated that Microsoft 365 data could be accessed securely through a protected application on an unmanaged iPhone while unmanaged access and risky data-transfer paths remained restricted.

## Skills Demonstrated

- Microsoft Intune
- Mobile Application Management
- App Protection Policies
- Microsoft Entra Conditional Access
- iOS BYOD
- Data-loss prevention controls
- Zero Trust
- Mobile security testing

## Technical Documentation

[View the full technical documentation (PDF)](https://github.com/guyleonchen/Zero-Trust-BYOD-MAM-Conditional-Access-Enforcement-/blob/main/Lab12%20Zero%20Trust%20BYOD%20(MAM%20%2B%20Conditional%20Access%20Enforcement).pdf)

---

[Return to Guy Cheneval's GitHub profile](https://github.com/guyleonchen)

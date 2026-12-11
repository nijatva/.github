# Security policy

## Reporting a vulnerability

Email **Vasudev.Social@rediffmail.com** with:

- the app and version (or the repository and commit),
- what you did, and what happened,
- the file or log that shows it, if you have one.

Please do not open a public issue for a vulnerability. You will get a reply within a week.

## What is in scope

| In scope | Out of scope |
|---|---|
| The vault's encryption or its provider permission | A rooted device with an unlocked bootloader |
| An app reading data it should not reach | A state-level attacker with physical access |
| A privacy claim that is not true | Google itself |
| A signature-permission bypass | Bugs in Android itself |

## What this suite promises

- **No ads, no analytics, no telemetry.** A release fails if an ad or analytics SDK is found in the APK.
- **No account, no cloud.** Nothing is uploaded; diagnostics stay on the device until you send them.
- **No INTERNET permission** in apps that do not need it. The three that do say so in their README.

If any of those three is false for an app, that is a security report, not a feature request.

## Supported versions

The latest release of each app. Older versions are not patched — install the current one.

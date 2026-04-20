---
layout: default
title: Privacy Policy
---

# Hercules App — Privacy Policy

**Effective Date:** April 20, 2026
**Last Updated:** April 20, 2026

Hercules ("we", "our", "the app") is the companion mobile application for the Hercules anti-jackknife hardware device. This Privacy Policy explains what information the app collects, how it is used, and your rights regarding that information.

## 1. Information We Collect

### Account Information
When you create an account, we collect:
- **Email address** (used for authentication)
- **Name** (used in your driver profile)
- **Password** (encrypted; we never store or see your plaintext password)

### Device and Operational Data
When the app communicates with a paired Hercules device, we collect:
- **Bluetooth device identifier** of your paired Hercules hardware
- **Activation events** (timestamps and trigger types for each engage/disengage event)
- **GPS coordinates** at the time of each activation event (latitude, longitude, accuracy), when location permission is granted
- **Vehicle speed** reported by the Hercules device at the time of each event

### Data We Do NOT Collect
- We do not collect your location continuously — GPS coordinates are only recorded at the moment of an activation event.
- We do not collect analytics, ad identifiers, or tracking data.
- We do not share any data with advertising networks or third-party trackers.
- We do not collect contacts, photos, calendar, or other personal data.

## 2. How We Use Your Information

- **Authentication:** Your email and password are used solely to sign you into the app.
- **Event History:** Activation events with GPS coordinates are stored so you can review your history and generate reports.
- **Offline Mode:** Your credentials are cached securely in the iOS Keychain so you can sign in without internet.
- **Profile:** Your name is displayed in the driver profile section of the app.

## 3. How Your Information Is Stored

- Account and event data is stored in our secure backend, hosted by Supabase Inc. in the United States.
- Sensitive data (passwords, cached credentials) is encrypted at rest on your device via iOS Keychain.
- Data in transit uses TLS 1.2+ encryption.

## 4. Third-Party Services

The app uses the following third-party services:
- **Supabase** — authentication and database storage
- **Apple iOS** — Keychain (credential storage), Bluetooth, Location Services, Notifications

No third-party analytics, advertising, or tracking SDKs are included.

## 5. Your Rights

You can:
- **Access and correct** your profile information from within the app.
- **Delete your account** by contacting us at the support email below. All associated data (account, events, GPS history) will be permanently deleted within 30 days.
- **Revoke permissions** (Bluetooth, Location, Microphone, Notifications) at any time via iOS Settings → Hercules.

## 6. Children's Privacy

Hercules is designed for commercial truck drivers and is not intended for users under the age of 17. We do not knowingly collect personal information from children.

## 7. Data Retention

- Account and activation event data is retained for as long as your account is active.
- If you delete your account, all associated data is permanently deleted within 30 days.

## 8. Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted at the URL where this policy is hosted, with an updated "Last Updated" date.

## 9. Contact

For questions, data access requests, or account deletion:
**Email:** [your support email]
**GitHub Issues:** https://github.com/jrbobbyhansen-pixel/hercules-app/issues

---

*This policy applies to the Hercules iOS app published by Hansen Capital Group LLC.*

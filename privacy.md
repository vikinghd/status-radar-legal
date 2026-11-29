# Status Radar — Privacy Policy

_Last updated: 2026-11-26_  
_Effective for: Status Radar v1.6.5 and later_

**Operator:** vikinghd research lab  
**Contact:** vikinghd+status-radar@gmail.com  
**App Name:** Status Radar  
**Availability:** Status Radar is available on the App Store for iPhone and iPad  
**Bundle ID:** com.vikinghd.StatusRadar

---

## 1. Information We Don't Collect

Status Radar does not collect, transmit, or sell any personal information. There is no account creation, no analytics SDK, no crash reporting SDK, no advertising SDK.

Specifically we have **zero** tracking: no IDFA access, no cross-app tracking, no third-party analytics. We don't know who you are or how you use the app.

## 2. Information Stored Only on Your Device

Everything stays on your device (and inside your personal iCloud Backup, if you have it enabled in iOS Settings — the same way any iOS app data is backed up):

| What | Where | Why |
|------|-------|-----|
| Services you subscribe to (e.g. "GitHub", "Notion") | SwiftData store on your device | To display the dashboard and send you notifications about those services |
| Your notification rules (Outage alerts only, Quiet hours) | UserDefaults on your device | To remember your preferences between launches |
| Onboarding completion flag | UserDefaults on your device | To know whether to show the first-run welcome screens |
| Last known status of each service (e.g. "investigating since 14:32") | SwiftData store on your device | To show status history and check whether to notify you of changes |

These are **never** synced to a server operated by us. They are **not** backed up to our servers. They only get backed up via your personal iCloud Backup if you have iCloud enabled in iOS Settings — the same way any iOS app data is.

## 3. Notification Permission

We ask for notification permission **after you finish onboarding**, from a banner on the Dashboard — not on app launch, and not before you have told us what you want to track. The banner has two buttons, "Enable Notifications" and "Not now"; the system prompt appears only if you tap "Enable".

If you decline:
- The app still works — you open it manually to check statuses.
- The badge count on the app icon may not appear in iOS 16+ (Apple enforces this; it is a system behavior, not hidden data collection).

If you accept:
- Notifications are sent locally by Status Radar only — we do not use Apple Push Notification service (APNs) for status alerts.
- Background refresh uses `BGTaskScheduler` (a system-managed background task) to poll each service about every 1 hour, **on your device**.

## 4. Network Requests

Status Radar makes outbound requests to read each subscribed service's public status page. We do this on your behalf — your IP address is sent to each status page provider (e.g. `status.notion.com`) exactly as if you had visited the page in Safari. We do not insert ourselves as a proxy.

| Provider | What we request | Why |
|----------|-----------------|-----|
| Each subscribed service's official status page | Their public `/api/v2/status.json` (read-only) | To know whether the service has an active incident |

We do **not** request your IP for analytics. We do **not** store any request or response beyond the current session.

## 5. In-App Purchases (Status Radar Pro)

The Pro tier uses Apple's standard In-App Purchase framework. Apple handles all payment processing; we never see your credit card, billing address, or Apple ID. We receive only an anonymous subscription status (active / not active, expiration date) from Apple, used locally to unlock Pro features.

Subscription auto-renews until cancelled. You can cancel in iOS Settings → [your name] → Subscriptions at any time.

## 6. Children

Status Radar is not directed at children under 13. We do not knowingly collect information from children.

## 7. Data Retention & Deletion

All data is on your device. You can erase it in two ways:

1. **In the app:** `Manage` → **Clear Local Data**. This removes every monitored service,
   your notification rules, your status history, and the Spotlight index for your services
   from this device, immediately. It cannot be undone.
2. **By deleting the app.** Deleting the app also deletes all of it.

If you want to keep the data:
- Don't delete the app (data stays)
- Standard iOS automatic iCloud Backup (if enabled) covers it

Your Pro subscription is **not** affected by clearing local data — it is managed by Apple and
can be restored with the **Restore Purchases** button in the paywall.

If you have feedback or a legal request, contact us at the address above. We will respond within 30 days.

## 8. Your Rights (GDPR / CCPA / etc.)

Since we have no data about you on our side, there is nothing to export, correct, or delete from our side. All your rights are exercised directly on your device:

- **Clear Local Data** in `Manage` (see §7) — erases everything the app stores about your usage
- Delete the app
- Use iOS Settings to manage subscriptions and notifications

## 9. Changes to This Policy

We will update this page before any change takes effect, with a new "Last updated" date. Major changes will be announced in-app on next launch.

## 10. Contact

For any questions: vikinghd+status-radar@gmail.com  
We respond within 7 days.

---

_Generated for Status Radar v1.6.5 on 2026-11-26. Operator: vikinghd research lab._

# Privacy Policy — Custom Vibrator / Haptic Test

**Effective date:** 2026-11-28
**Applies to:** the "Custom Vibrator / Haptic Test" mobile application (`hannepps.tools.vibrationtest`, the "App")

## Who is responsible for your data

The App is published by Hannepps ("we", "us"). For the purposes of the EU/UK General Data Protection Regulation, the data controller is:

> _Hannes Hattenbach_
> _Handjerystr. 71_
> _12159 Berlin DE_
> Email: hannepps@h-h.win

## At a glance

- The App is **ad-supported**. Ads are served by Google AdMob. In the EEA, the UK and Switzerland these are *limited ads*, which use no advertising identifier, unless you allow more relevant ads in Google's consent form. In Canada, Japan and Brazil you can switch off personalized ads under *Privacy settings → More relevant ads*.
- **Usage statistics** (Google Analytics for Firebase) are **off in the EEA, the UK, Switzerland, Turkey, South Korea, China and India** unless you switch them on under *Privacy settings → Help improve the app*. In Canada, Japan and Brazil they are on by default and you can switch them off in the same place. Elsewhere they are on.
- We have **no user accounts you sign up for and no servers of our own**. We never see your name, email, or contacts. For feedback and public patterns, the App uses a random **anonymous ID** (see *Anonymous ID and App Check*).
- If you choose to **send feedback** from the App, its text is stored in our Google Firebase database in Frankfurt, Germany, without any identifier that links it to you or your device.
- We do **not** collect GPS or precise location.
- Your vibration patterns, presets, and settings are stored **only on your device**, unless you choose to **make a pattern public** — then everyone using the App can see and use it.
- If you use **notification vibrations**, everything they record about other apps' notifications stays **on your device** (see *Notification vibrations*).
- You can remove ads permanently with a one-time in-app purchase.

## What we do not collect

To be explicit, the App does not collect, request, or transmit:

- Precise or GPS location. The App declares no location permission.
- Your name, email address, phone number, contacts, or calendar.
- Photos, camera, microphone, or files from your device.
- Your vibration patterns, presets, favourites, or app settings. These are written to local storage on your device and are never uploaded, except a pattern you choose to make public (see *Public patterns*). Uninstalling the App deletes them.

The App declares these Android permissions: `VIBRATE` (to drive the vibration motor), `WAKE_LOCK` (to keep the device awake while a pattern plays), `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE` and `POST_NOTIFICATIONS` (to keep playing in the background and show the notification that says so, only if you choose that setting), `INTERNET` (for ads, analytics, sending feedback and public patterns), and the advertising-identifier permission (`AD_ID`) described below. If you use notification vibrations, you also grant the App *Notification access* yourself in Android's settings, and may pair it with a companion device (see *Notification vibrations*).

## What is collected, by whom, and why

We do not operate servers of our own. All data described here is collected by Google, through SDKs embedded in the App: either as our service provider, or as an independent controller where stated.

### 1. Advertising — Google AdMob

To show ads, the AdMob SDK processes:

- **Your device's advertising identifier** (Google Advertising ID on Android, IDFA on iOS) — a resettable ID used to measure ad performance and to select relevant ads. Where the App requests non-personalized or limited ads (see *Consent and personalized ads*), ads are not selected based on it.
- **Your IP address**, from which an **approximate location** (typically country- or city-level) may be inferred to serve region-appropriate ads and comply with local law. This is not GPS data and does not identify your address.
- **Device and app information** such as device model, operating system version, language, and App version.
- **Ad interaction data** such as which ads were shown, viewed, or tapped.

Google acts as an independent controller for some of this processing. See [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites) and the [AdMob/AdSense privacy notice](https://support.google.com/admob/answer/6128543).

### 2. Analytics — Google Analytics for Firebase

The App can send usage statistics to Google Analytics for Firebase, a service of Google Ireland Ltd., which processes the data on our behalf under Google's data processing terms. We use it, only in aggregate, to see which features are used and where the App has problems.

**When it is on:**

- **In the EEA, the UK, Switzerland, Turkey, South Korea, China and India**, and wherever the App cannot tell where you are (see *How the App tells where consent is required*), it is **off** until you switch it on under *Privacy settings → Help improve the app* and confirm in the dialog that follows.
- **In Canada, Japan and Brazil** it is on by default, and you can switch it off in the same place.
- **Everywhere else** it is on, and the App does not offer the setting.
- Before that decision is made, nothing is collected.

**What it collects while on:**

- A random **app instance ID**, generated by Firebase and stored on your device, so uses of the same installation can be counted together. Your advertising identifier is **not** collected.
- **Usage events** — sessions, first open, App updates, screens opened, and features used: starting and stopping playback, selecting, saving, renaming or deleting a pattern, changing speed, repeat or the keep-running setting, opening the menu, tapping the ad-free upgrade, completed purchases, the rating prompt being shown, your answer to the *Do you like the app?* question, the length of feedback you send (not its text), and the notification-rule screens you open and how you unlocked a new rule (purchase, ad or neither), never which apps, notifications, texts or contacts. For your own patterns only *that* something happened is recorded, never their names or contents; the names of the built-in presets are recorded.
- **Device and app information** — device model, operating system version, language, App version, and the variant of a small experiment you were assigned to (which of two prompts the App shows).
- **Your IP address**, used by Google to derive your country and not stored.

**What it is not used for:** advertising. The App tells Firebase that none of this data may be used for ads or ad personalization, and Google signals are switched off.

When you switch it off, collection stops and the app instance ID is deleted from your device. See [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites) and [Firebase's privacy and security information](https://firebase.google.com/support/privacy).

### How the App tells where consent is required

To decide whether usage statistics may start without asking, the App checks on your device: the country of your Google Play or App Store account, the country of your mobile network and SIM card (Android only), your time zone, and your language and region setting. If any of these points to one of the countries above, the strictest rule among them applies; if none of them tells where you are, usage statistics stay off until you switch them on. This check runs entirely on your device; its inputs and result are not sent to us or anyone else. It also uses Google's consent SDK, which asks Google's servers whether consent rules apply in your region.

### 3. Purchases — Google Play Billing

If you buy the ad-free upgrade, the transaction is handled entirely by Google Play. **We never receive your payment details.** The App receives confirmation that the purchase succeeded and records a flag in local storage on your device so ads stay off. See [Google's Privacy Policy](https://policies.google.com/privacy).

### 4. Ratings prompt

After you have used the App for a while, it may ask once whether you like it. If you do, it may ask you to rate it; that prompt is shown by the Google Play in-app review flow, any review you write goes to Google Play, not to us, and is governed by Google's terms. If you don't, it offers you to tell us what could be better (see *Feedback*). Your answer is remembered on your device so the question is not asked again, and is part of usage statistics if they are on.

### 5. Feedback — Cloud Firestore

If you write feedback in the App and tap *Send*, it is stored in a database in Google Cloud Firestore (part of Firebase), operated by Google Ireland Ltd. on our behalf under Google's data processing terms, in the region `europe-west3` (Frankfurt, Germany). Nothing is sent unless you tap *Send*.

Each piece of feedback consists of:

- the **text you wrote** (up to 1000 characters) — please do not include personal details;
- the **time** it was received;
- your **platform** (Android or iOS), the **App version**, and your device's **language and region setting**;
- your device's **manufacturer**, **model** and **operating-system version**, so we can tell which phones a problem affects.

This also applies to feedback on the notification-vibration beta; it contains nothing the App recorded about your notifications, only what you type.

It is not stored with the app instance ID, your advertising identifier, your anonymous ID, or any other identifier, so we cannot tell which device sent it. Google processes your **IP address** to deliver it, but it is not stored with the feedback. Only we can read it; the App can add feedback but not read any back. We use it only to improve the App.

### 6. Public patterns — Cloud Firestore

If you tap *Make public* on one of your patterns and confirm, the pattern is stored in the same Cloud Firestore database as feedback (Google Ireland Ltd., on our behalf, region `europe-west3`, Frankfurt, Germany) and shown to everyone using the App, who can play it and save a copy. What is published:

- the pattern's **name**, as you gave it — please do not put personal details in it;
- its **curve** (intensity and duration of each step), **speed**, and whether it **repeats**;
- the **time** it was published;
- your **anonymous ID** (see *Anonymous ID and App Check*), so only you can take the pattern back and it is not shown to you as someone else's. Other installations of the App receive it along with the pattern, but it says nothing about who you are.

No app instance ID or advertising identifier is stored with it. Google processes your IP address to deliver the request, but it is not stored with the pattern. Nobody can change a public pattern, not even you; editing it afterwards only changes your own copy. You can take it back at any time with *Make private* in its menu; copies others saved before stay with them. To have one removed otherwise, email us its name and roughly when you published it.

You can **report** someone else's public pattern from its menu. A report is stored with the pattern together with your anonymous ID and the time, so each installation can report a pattern only once; your device also remembers it, and no longer shows you the pattern. A pattern reported three times is hidden for everyone. Only we can see who reported what. We may also remove public patterns at any time, for example ones with offensive names.

### 7. Anonymous ID and App Check — Firebase

To keep feedback and public patterns from being abused, the App uses two Firebase services, run by Google Ireland Ltd. on our behalf:

- **Firebase Authentication** gives the App a random **anonymous ID** the first time you open the pattern gallery, open a pattern's menu, or send feedback; not before. You do not sign up, and it is not linked to your name, Google account, app instance ID or advertising identifier. It is stored on your device and in Firebase, together with when it was created and last used; clearing the App's data or uninstalling it ends its use, and a new one is created next time.
- **Firebase App Check** confirms that requests come from the unmodified App on a genuine device. On Android it uses Google Play Integrity, on iOS Apple's App Attest or DeviceCheck: Google or Apple check your device and the App and return a short-lived token, which goes along with each request. Neither we nor Google's database learn anything about you from it.

If either is not available on your device, the App works as usual, only without feedback and public patterns.

### 8. Notification vibrations — only if you use them

The App can give other apps' notifications their own vibration. Everything this feature records stays **on your device**: it is never sent to us, to Firebase, to advertisers or anyone else.

- **Only after you allow it.** The App explains the feature and then opens Android's *Notification access* settings, where you grant access yourself. Until then its notification listener is switched off. If you revoke access, recording stops; what was already recorded is deleted after 30 days, or right away when you clear the App's data or uninstall it.
- **What is recorded:** for each notification from another app, which app it came from (name, package, icon), its notification channel (ID and name — some apps put an account's email address or a phone number into these), category, time, importance and how it is set to vibrate and sound, the length of its title and text and how many actions, people or messages it has, when and why it was removed, and the state of your phone at that moment (screen on, locked, in a call, Do Not Disturb, ringer mode, headphones or Bluetooth audio connected). The notification's own ID is stored only as a salted hash. Entries are kept for at most 30 days and 10,000 notifications; the list of apps (name, package, icon) stays until you clear the App's data.
- **Notification texts** — title, text, sender names and conversation names — are kept only while *Remember notification texts* is on. It is on by default, shown when you grant access, and can be switched off under *Privacy settings*; switching it off deletes the stored texts. They are used only to show you which past notifications a rule would match. Rules themselves check each new notification as it arrives and store nothing of it.
- **Contacts:** the App has no access to your contacts. Only a contact you pick in Android's contact picker for a rule is stored in that rule: its name, phone numbers and Android's lookup key.
- **Backups:** your rules are part of Android's own backup of your device (for example Google's backup of your account, if you have it on), so they move with you to a new phone. The notification log, the texts, and which apps' vibration the App has taken over are excluded.
- **Silencing an app's own vibration:** when you ask for it, the App turns off the vibration of another app's notification channels on your device and can give it back later. Android only allows this after you pair the App with a companion device in a system dialog. You can pick any nearby device; the App never connects to it or sends it anything. Without pairing you can do the same yourself in Android's settings.
- **Ads:** saving a rule may offer a rewarded ad from Google AdMob (see *Advertising*); it receives no notification data.

## Legal bases for processing (EEA/UK)

- **Consent** (Art. 6(1)(a) GDPR, and § 25(1) TDDDG in Germany for storing the app instance ID on your device) — for usage statistics. You give or withdraw it under *Privacy settings → Help improve the app*, at any time and with effect for the future. Giving it is voluntary; the App works the same either way.
- **Consent** (Art. 6(1)(a) GDPR, and § 25(1) TDDDG in Germany) — for personalized ads in the EEA, the UK and Switzerland, given in Google's consent form where the App offers it (see *Consent and personalized ads*).
- **Legitimate interests** (Art. 6(1)(f) GDPR) — for storing and reading feedback you choose to send, to improve the App; for publishing patterns you choose to make public and showing them to others; for the anonymous ID and App Check, to protect these features from abuse (storing the ID on your device is strictly necessary for the feature you are using, § 25(2) TDDDG); for limited and non-personalized ads, basic fraud and invalid-traffic prevention, checking on your device whether consent is required, and keeping the App working and secure.
- **Contract** (Art. 6(1)(b) GDPR) — for processing your in-app purchase and honouring the ad-free entitlement.

## Consent and personalized ads

The App never shows a consent dialog on its own. Where the App offers it, the setting *Privacy settings → More relevant ads* in the App's menu shows whether ads may currently be personalized. It is not shown if you bought the ad-free upgrade.

- **In the EEA, the UK and Switzerland** you see Google's *limited ads* by default: ads selected without your advertising identifier and without storing or reading anything on your device for advertising. Google may still use cookies or local storage to detect invalid traffic and fraud, and uses your IP address to deliver the ad. Where the App offers it, tapping *More relevant ads* opens a consent form from Google, a Google-certified consent management platform, in which you can allow personalized ads and change or withdraw that choice later. Where no such form is available, the setting stays off.
- **In Turkey, South Korea, China and India**, and wherever the App cannot tell where you are (see *How the App tells where consent is required*), the App requests non-personalized ads, which are selected using coarse context such as your country rather than your interests.
- **In Canada, Japan and Brazil** ads may be personalized based on your advertising identifier. You can switch that off under *Privacy settings → More relevant ads*; the App then requests non-personalized ads.
- **Everywhere else** ads may be personalized based on your advertising identifier. You can turn that off in your device settings (see below).

Your choice about personalized ads is separate from your choice about usage statistics; neither affects the other.

## Your choices and how to opt out

- **Usage statistics** — switch them on or off under *Privacy settings → Help improve the app* in the App's menu, where the App offers it (see *Analytics*).
- **Personalized ads** — switch them on or off under *Privacy settings → More relevant ads* in the App's menu, where the App offers it (see *Consent and personalized ads*).
- **Turn off ad personalization system-wide** — Android: *Settings → Privacy → Ads → Delete advertising ID* (or *Opt out of Ads Personalization*). iOS: *Settings → Privacy & Security → Tracking*.
- **Reset your advertising identifier** — this breaks the link to previously collected ad data. Android: *Settings → Privacy → Ads → Reset advertising ID*.
- **Adjust Google's own ad settings** — [myadcenter.google.com](https://myadcenter.google.com).
- **Remove ads entirely** — buy the one-time ad-free upgrade in the App. Once active, the ads SDK is not initialized and no advertising data is sent.
- **Stop everything** — uninstall the App. This ends all collection and deletes all locally stored data.

## Your rights

Depending on where you live, you may have the right to access, correct, delete, restrict, or object to the processing of your personal data, to withdraw consent, and to data portability. To exercise these rights, email **hannepps@h-h.win** and we will respond within the period required by law (one month under the GDPR).

Because we hold no accounts and our only server-side records are feedback, public patterns and reports, linked at most to a random anonymous ID, we usually cannot identify you from an advertising identifier alone. To have your public patterns, reports and anonymous ID deleted, email us the names of the patterns you published, if any. To have feedback you sent deleted, email us roughly when you sent it and what it said. For data held by Google, please also use Google's own privacy controls linked above, as Google is best placed to act on it. If you are unsatisfied with our response, you may lodge a complaint with your local data protection authority.

### United States — California and similar state laws

We do not sell personal information for money. However, sharing your advertising identifier with Google for personalized advertising may qualify as "sharing" for cross-context behavioral advertising under the CCPA/CPRA and similar state laws. You can exercise your right to opt out of this by disabling ad personalization in your device settings or by buying the ad-free upgrade. We do not knowingly process sensitive personal information, and we do not discriminate against users who exercise their rights.

## International transfers

Google processes data in the United States and other countries outside the EEA/UK. Feedback and public patterns are stored in Frankfurt, Germany, though Google may still access it from elsewhere to operate the service. Anonymous IDs (Firebase Authentication) are not tied to a region and may be processed in the United States. Where required, these transfers rely on the European Commission's Standard Contractual Clauses and, where applicable, the EU-U.S. Data Privacy Framework. See Google's privacy policy for details of its safeguards.

## Retention

Feedback you send is kept for as long as it helps us improve the App, public patterns until you take them back or for as long as the App offers them, and reports for as long as the pattern they concern; anonymous IDs in Firebase until we delete them, at the latest when the App no longer offers these features. Any of these is deleted earlier on request (see *Your rights*). Apart from that we retain nothing ourselves. Data collected by Google is retained according to Google's published retention policies — Firebase Analytics data is retained for the configured window (currently 2 months for user-level data) and advertising data per Google's ad data retention rules. Your choice about usage statistics is stored on your device, like your other settings. Data stored locally on your device persists until you clear the App's storage or uninstall it; what notification vibrations record is deleted after 30 days (see *Notification vibrations*).

## Children

The App is not directed to children under 13, and we do not knowingly collect personal information from them. The App is not enrolled in Google Play's Families programme, and ads are not served to users identified as children. If you believe a child has provided personal information through the App, contact **hannepps@h-h.win** and we will delete what we can and ask Google to do the same.

## Security

We minimise risk by design: there is no account to compromise and no server of our own to breach. The only data at rest under our control is feedback and reports, which only we can read, and the patterns people made public, stored in Firestore with at most a random anonymous ID. App Check makes sure only the genuine App can reach them. Data in transit to Google's services is encrypted using TLS. No method of transmission or storage is completely secure, and we cannot guarantee absolute security.

## Changes to this policy

We may update this policy as the App or the law changes. Material changes will be announced in the App or in the release notes, and the effective date above will be updated. Where a change requires it, we will ask for your consent again.

## Contact

Questions about this policy or about privacy in the App:

**Email:** hannepps@h-h.win

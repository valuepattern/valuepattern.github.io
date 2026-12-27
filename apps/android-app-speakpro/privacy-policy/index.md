---
layout: default
title: Stage Sensei Privacy Policy
description: Privacy Policy for the Stage Sensei apps for Android and iPhone, published by Value Pattern.
permalink: /apps/android-app-speakpro/privacy-policy/
---

# Privacy Policy for Stage Sensei

**Effective date:** December 27, 2026  
**Publisher:** Value Pattern  
**App:** `com.valuepattern.speakpro` on Google Play (Android) and the App Store (iPhone)  
**Contact:** [support@valuepattern.com](mailto:support@valuepattern.com)

Stage Sensei helps you practice public speaking and negotiation, on Android and on iPhone. You record yourself, and the app gives you feedback
on how you spoke and what you said. Some of that feedback comes from AI, which means your speech leaves your phone.
This policy explains exactly what is sent, who handles it, how long it is kept and how to delete it. Where the two
apps differ, it says which is which.

## The short version

- To review a speech, Stage Sensei sends its recording to our server, which has it transcribed and assessed by OpenAI.
- Our server never stores the recording. It keeps each speech's transcript, feedback and score with your account,
  encrypted with a key that belongs to your account alone, until you delete the speech, your data or your account.
  When you sign in on a new install or a new phone, the app brings your speeches back from our server, with their
  transcripts and feedback.
- Your recordings stay on your phone, and are not included in Android or iCloud backups. A recording can't be played on another
  phone or after a reinstall.
- Speeches you record before you sign in stay on your phone, and nothing from them reaches our server until you sign
  in. The first account you sign in with on that phone keeps them.
- Unless you turn it off in Settings, the app sends Google Firebase usage statistics and crash reports. They never
  include your speeches, transcripts or recordings.
- If you subscribe to Pro, Google Play (on Android) or the App Store (on iPhone) handles the payment. We never see
  your card or payment details; we receive the subscription's status from Google or Apple so we can turn Pro on and
  off.
- If you sign up with your email address, we email you a one-time code through our email provider, Resend, to confirm
  the address is yours. An email account and a Google account with the same address are one account.
- There are no ads, and we don't sell or share your data for advertising.
- You can delete a single speech, everything our server holds, or your whole account, from the app at any time.

## Your account

You can record speeches without an account; you need one for AI reviews. On Android, negotiation practice needs one
too, and after you sign out the app asks you to sign in again before you record. You can create one in any of these
ways:

- **With Google.** We receive your Google account's ID, email address, name, and whether Google has verified the
  email address. We never see your Google password.
- **With Apple (iPhone).** We receive the ID Apple gives your account for Stage Sensei, the email address Apple
  shares (your own, or a private relay address if you chose Hide My Email) and whether it is a relay address. Apple
  may also share your name; we don't store it. We keep a token from Apple, encrypted, only to tell Apple to end
  Stage Sensei's access when you delete your account. Apple tells our server when you turn email forwarding on or
  off, stop using Sign in with Apple with Stage Sensei, or delete your Apple Account: we update the address, or sign
  you out on every phone and, for a deleted Apple Account, unlink it from your Stage Sensei account.
- **With your email address and a password.** We store the email address as you typed it, when it was confirmed, and
  a one-way hash of the password (argon2id). We can't read your password. Accounts created earlier with a username
  instead of an email address keep working; for those we store the username and the password's hash.

**Email codes.** To create an account with your email address, or to set a new password, we email a 6-digit code to
that address. We store only a keyed hash of the code, with the address and when it expires; it works once, for 15
minutes, and is deleted when it is used or within a day after it expires. The email holds the code and, if the address
already has an account made with Google, says so; it never includes your name or anything from your speeches. If
someone tries to sign up with an address that already has an account, that address gets a short notice
instead of a code.

**One account per address.** If the email address you sign up with is the verified email address of an existing
Stage Sensei account made with Google, the password is added to that account instead of creating a second one, once
you enter the code we email you. Likewise, if you first sign in with Google and Google reports a verified email
address that already has a Stage Sensei account with a password, you are signed in to that account. Either way you
can then use both ways to sign in. Signing in with Apple joins an existing account the same way, but only when Apple
shares your own verified address, not a private relay address. For Gmail addresses, we treat addresses that differ only by dots, a "+" suffix or
"googlemail.com" as the same address, because Gmail delivers them to the same inbox.

Each phone you sign in on gets its own sign-in session. We store a hash of the session token, the phone's model
name (for example "Pixel 9" or "iPhone18,2"), whether the session was opened on a physical device, an emulator or
Simulator, or one of Google's test devices, the version of Stage Sensei it runs, and when the session was last used. To recognize Google's test devices, our server compares the
phone's IP address with the address ranges Google publishes for them; the address itself isn't stored. The account
keeps the kind of device it was created on. On Android, the session token is encrypted with
a key kept in Android's secure key store; on iPhone, it is kept in the iPhone's Keychain, only on that phone and not in
iCloud.

We also keep how many seconds of your recordings have been analyzed, so we can apply the free limit. This count
stays with the account even if you delete your speeches. Whether you have Pro is worked out from your Google Play
subscription (see below), or from Pro given to your account by Value Pattern staff, which we record with who gave it,
when, and until when.

For our costs and spending limits, we keep a daily usage total for each account: how many AI requests of each kind
were made, how many seconds of audio and how many tokens they used, and what they cost us. It holds no words from
your speeches. It stays when you delete your data; when you delete your account, it is no longer linked to you.

**Prevention of abuse.** To enforce the limits of the free tier and the monthly usage limits, and to prevent misuse
of the service, we maintain a pseudonymous identifier derived from your Google or Apple account identifier, email address or
username, which cannot be used to recover any of them. For an email address, it is derived from the address without
letter case, a "+" suffix or, for Gmail, dots, so that variants of one address count as one person. We may suspend any account that we reasonably believe has been used in breach of our
[Terms of Use](/apps/android-app-speakpro/terms/), and we record the fact of the suspension, its date and the reason
for it. Upon deletion of your account, we retain the identifier, together with the amount of free analysis time
used and the suspension status of the account, if any, for a period of one year, and we retain its association with
the deleted account's daily usage totals until the end of the following calendar month at the latest. This information is used solely for the purposes
described in this paragraph.

**Device and app integrity.** On Android, when you create an account, when you ask for an emailed code and each time a
recording is submitted for analysis, the app requests an integrity verdict from Google Play, and our servers submit that
verdict to Google for verification. The verdict indicates whether the request originates from an unmodified copy of
Stage Sensei installed through Google Play on a device that passes Android's integrity checks. For each verification we
record whether it succeeded, failed or could not be carried out, the category of any failure, the phone's model, its
system version, the version of Stage Sensei and the time. We keep these records for 90 days, and delete them earlier if
you delete your account or your data. The record for an emailed code is not linked to an account or an email address. If
the verification fails when an account is created, we also keep the category of the failure with the account until it is
deleted. Free accounts for which it failed share a daily limit on AI analysis, so a new speech may have to wait until the
next day. This ends once one of the account's recordings passes. We may decline requests that fail verification.

On iPhone, the app uses Apple's App Attest instead: when you create an account and each time a recording is submitted
for analysis, it proves to our server that the request comes from an unmodified copy of Stage Sensei on a genuine
Apple device. Our server keeps the key App Attest made for that installation of the app (its public part, a counter,
Apple's receipt, and when it was first and last used), and which key created each account, so the number of free
accounts one phone creates can be limited. It keeps the network address a new key came from for two days, to limit
how many keys one network registers. We record the result of each of these checks, and apply the shared daily limit, in
the same way as on Android.

## What happens when you practice

**On your phone.** Stage Sensei records your speech and measures your pace, pauses and timing on the phone itself. The
live word count during a speech uses on-device speech recognition (Android's, or Apple's on iPhone), so that audio is
not sent anywhere.
Recordings, transcripts, scores and history are stored in the app's private storage. They are excluded from Android cloud
backup and iCloud backup, and from transfers to a new phone. On iPhone, iOS also keeps them encrypted after a restart until
the phone is first unlocked. You can have recordings deleted automatically after analysis in
Settings. When you sign in, the app brings back from our server each of your speeches with its review: its date,
exercise, language, length, score, title, transcript, feedback, the measurements behind the voice charts, and whether
you marked it as a favorite. Recordings are not brought back. Searching your speeches for words happens on the phone,
in the transcripts stored there; nothing is sent.
On Android, practice reminders are planned on the phone itself. For that the app remembers, only on the phone, the time
of day you last opened it, how many reminders it has shown and whether you want them. The reminders end for good when
you finish your first speech.

**Sent for review.** When a speech is analyzed, the app sends our server:

- the recording, as an audio file;
- the transcript, with the time each word was spoken;
- what the app measured, such as pace and pauses;
- the exercise, topic or title, the speech's language and its length;
- after the review, the score out of 100 the app worked out from the feedback;
- the speech's whole review as the app shows it (its title, transcript, feedback, scores, markers and the measurements
  behind the voice charts, but not the recording), each time it changes, so a new install can show it again.

For a negotiation it sends each spoken turn, the scenario you chose and its difficulty.

**What our server does with it.** It sends the audio to OpenAI to be transcribed, and the transcript and
measurements to OpenAI to write the feedback: ratings, what worked, what to fix and suggested rewrites. In a
negotiation, OpenAI also plays the other side. The recording is held in memory only for as long as transcription
takes, and is never written to our database or disks. If the app sends the same recording again because the
connection dropped, our server gives back the first transcript instead of charging your minutes twice; it keeps that
answer for 24 hours, encrypted with your account's own key.

**What our server keeps.** For each speech or negotiation it keeps:

- the date, exercise and language, the speech's length and word count, its score, and whether you marked it as a
  favorite;
- its review as the app sent it, encrypted with your account's own key (see Security);
- for 90 days, a separate copy of the transcript with word timings and the topic, and a record of each AI request:
  what was sent to the model and what it answered, how long it took, what it cost and which version of the app sent
  it.

We use these to run the service, to bring back your speeches on a new install, to fix problems and to improve the
feedback. Value Pattern staff can read the 90-day transcript copies and AI request records in a private admin panel,
which only allowlisted staff accounts can open, and every time staff open an account or a speech it is logged. The
admin panel can't open the reviews stored with your account. The admin panel shows each account's email address or
username, so staff can answer support requests.

## Pro subscription and payments

Pro is a subscription sold through Google Play on Android and through the App Store on iPhone. The store takes the
payment and handles billing, renewals, refunds and cancellation under its own terms: the
[Google Play terms](https://play.google.com/about/play-terms/) and [Google's privacy policy](https://policies.google.com/privacy),
or Apple's [Media Services terms](https://www.apple.com/legal/internet-services/itunes/) and
[privacy policy](https://www.apple.com/legal/privacy/). We never receive your card number, billing address or other
payment details.

**On Android (Google Play):**

- **What the app sends Google Play:** when you buy, a random code that stands for your Stage Sensei account (not your name
  or email), so the purchase can be matched to your account.
- **What the app sends our server:** the purchase token Google Play gives the app, after you buy, each time the app
  starts, and when you tap Restore purchase.
- **What we receive from Google Play:** for each subscription, its plan (yearly or monthly), any offer such as a free
  trial, its status (for example active, canceled, in a grace period or expired), when it started and when it
  renews or ends, whether it renews automatically, the price and currency, the order number, and whether it is a
  test purchase. Google also notifies our server when a subscription changes, through Google Cloud Pub/Sub.
- **What we keep:** that information with your account, for as long as you have the account, so we know whether you
  have Pro. It is deleted with your account.

**On iPhone (App Store):**

- **What the app sends the App Store:** when you buy, your Stage Sensei account's ID (not your name or email), so the
  purchase can be matched to your account.
- **What the app sends our server:** the signed transaction the App Store gives the app, after you buy, each time the
  app starts, and when you tap Restore purchase.
- **What we receive from Apple:** for each subscription, its plan, any offer such as a free trial, its status, when it
  started and when it renews or ends, whether it renews automatically, whether it was refunded, the price and
  currency, its transaction IDs, and whether it is a test purchase. Apple also notifies our server when a
  subscription changes, through App Store Server Notifications, and our server asks Apple for a subscription's current
  status when it needs it.
- **What we keep:** that information with your account, for as long as you have the account. It is deleted with your
  account.

Deleting your Stage Sensei account doesn't cancel the subscription. Cancel it first: on Android in Google Play under
**Payments & subscriptions › Subscriptions**, on iPhone in **Settings › your name › Subscriptions**, or with
**Manage subscription** in Stage Sensei's Settings.

## Usage statistics and crash reports

To see how Stage Sensei is used and to fix crashes, the app uses Google Analytics for Firebase and Firebase
Crashlytics. You can turn both off under **Settings › Privacy and analysis › Share usage statistics and crash reports**; turning
it off also deletes crash reports not yet sent.

- **Usage statistics:** that you signed up or signed in (and whether with Google or a password), that a speech was
  started, finished and reviewed, its exercise and its length in broad ranges (such as "1 to 3 minutes"), that the
  free minutes or the month's recording minutes ran out, that the Pro screen was shown and from where in the app,
  that the sign-in screen was offered and from where in the app, that a practice reminder was shown or opened and which
  of the seven it was, whether you allowed notifications when the app asked, and that Pro was bought, with the plan and
  whether it began with a free trial. Firebase also records Google Play purchases on
  its own: the product, price and currency. Firebase adds an identifier for this installation of the app, the phone's model, Android
  or iOS version, language and country, the app's version, and, on Android, which Google Play listing led to the
  install.
- **Screens and taps:** which of the app's screens you open, and which buttons, tabs, menu items and chips you tap.
  Each is recorded under a fixed name written in the app's code, such as "history" or "get_pro". The name can show a
  choice you tapped, such as an exercise, a difficulty or a plan. It never includes anything you type, or your titles,
  topics or transcripts.
- **Crash reports:** what the app was doing when it crashed, the phone's model and state (such as free memory), and
  an identifier for this installation.

They never include your speeches, transcripts, recordings, titles, topics, name or email. Stage Sensei doesn't collect
the advertising ID and sends no advertising signals. Google keeps usage statistics linked to the installation for
2 months and crash reports for 90 days.

## Who else handles your data

We use these service providers to run Stage Sensei, and only for that purpose:

- **OpenAI.** It transcribes speeches and writes the feedback. Under OpenAI's API terms, the data we send is not
  used to train OpenAI's models. OpenAI may keep it for up to 30 days to detect abuse, then deletes it. We ask
  OpenAI not to store our requests beyond that. With each request we send a code derived from your account, which
  is not your name or email, so OpenAI can tell accounts apart if it finds abuse.
- **Cloudflare.** It runs our server. Like any web host, it handles your phone's IP address and request details
  to deliver requests and protect against attacks. Its request logs are kept for a few days.
- **Render.** It hosts our database, which holds your account, transcripts and feedback, in Ohio, United States.
- **Resend.** It sends the emails with your sign-up or password codes, and a notice when Google or Apple sign-in is
  added to your account. It receives your email address and the email's text (including any code), and sends them through Amazon Web Services in the United States. Resend keeps a copy of each email
  it sent, and whether it was delivered, for 30 days.
- **Apple.** On iPhone it provides Sign in with Apple, if you choose it; the App Store, which sells and bills the Pro
  subscription and tells our server its status; and App Attest, which verifies that requests come from Stage Sensei
  on a genuine Apple device.
- **Google.** It provides Sign in with Google, if you choose it; Google Play, which sells and bills the Pro
  subscription and tells our server its status; Google Play Integrity, which verifies that requests come from Stage Sensei
  as installed through Google Play; and Firebase's usage statistics and crash reports, unless you turn
  them off.

We don't sell your data, share it for advertising, or give it to anyone else, unless the law requires it.

## Security

Every connection between the app and our server is encrypted (HTTPS). Each account has its own encryption key, and
your speeches' reviews are encrypted with it before they are stored. That key is itself stored encrypted with a
master key that only our server's app-facing part holds, and our server opens a review only to send it back to you,
signed in to your account. Someone with a copy of our database alone can't read them, and deleting your data or your
account deletes the key, so copies in backups can't be read either. The 90-day transcript copies and AI request
records are encrypted with a different key, which only our admin panel holds. Passwords and session tokens are stored only
as hashes. The database accepts only encrypted connections, and the server's own access is limited to reading and
writing rows. The admin panel sits behind a separate sign-in that only Value Pattern staff can pass. To stop abuse,
our server counts requests by IP address, email address, username and account, and deletes those counts within a
day.

## How long we keep data

- **Your speeches' reviews (transcript, feedback, score):** until you delete the speech, your data on the server or
  your account.
- **The admin panel's copy of transcripts and topics, and AI request records:** 90 days from when they were made, then
  deleted automatically.
- **Recordings:** never stored on our server. On your phone until you delete them.
- **Your account:** until you delete it. A sign-in session ends after 180 days without use.
- **Email codes:** until used, or up to one day after they expire (15 minutes after they are sent). **Copies of the
  emails at Resend:** 30 days.
- **Rate-limit counts:** up to one day. **The network address a new App Attest key came from (iPhone):** two days.
- **Results of app and device checks:** 90 days.
- **A transcript kept so a repeated upload isn't charged twice:** 24 hours.
- **An App Attest key (iPhone):** until no account was created with it and it hasn't been used for a year.
- **Daily usage totals:** linked to your account until you delete it, then kept without it.
- **Pro subscription records:** while you have your account; deleted with it. Google Play and the App Store keep their
  own records of your purchases under their own policies.
- **After deleting your account:** the pseudonymous identifier, with the free analysis time used and any
  suspension status, for one year.
- **Firebase usage statistics:** 2 months at Google. **Crash reports:** 90 days at Google.

## Your choices and rights

In a speech's menu, **Delete speech** deletes that speech from your phone, with its recording, and its transcript,
feedback, score, review and AI request records from our server, right away.

In the app, under **Settings › Your data**, on Android from version 1.1.10:

- **Delete recordings** deletes every recording from your phone. Your transcripts, feedback and scores stay.
- **Delete all my speeches** deletes every speech from your phone, with its recording. If you are signed in, it also
  deletes every transcript, all feedback, every score, every stored review and every AI request record for your account
  from our server right away, together with your account's encryption key, so a new install has nothing to bring back.
  Your account stays.

On iPhone, and on Android before version 1.1.10:

- **Delete my data on the server** deletes the same things from our server right away. Your speeches on the phone and
  your account stay.
- **Delete my speeches from this phone** removes your speeches and recordings from the phone. What our server
  keeps stays there, so the app can bring your speeches back.

On both:

- **Delete account** deletes your account and everything our server holds for it right away, and signs you out on
  every phone. If you signed in with Apple, it also tells Apple to end Stage Sensei's access. It doesn't cancel a Pro
  subscription; cancel that in Google Play or the App Store first.

You can also delete your account without the app; see
[Delete your Stage Sensei account](/apps/android-app-speakpro/delete-account/).

Depending on where you live, you may have the right to access, correct, delete or export your data, or to object
to how it is used. Email [support@valuepattern.com](mailto:support@valuepattern.com) and we will answer within 30
days. If you are in the EU or the UK, you can also complain to your data protection authority.

We process your data to provide the service you asked for: transcribing and assessing your speeches. Our service
providers may process it outside your country, including in the United States, under their standard data
protection terms.

## What Stage Sensei doesn't do

- No ads, and no advertising ID.
- No tracking across other apps or websites.
- No location, contacts, camera or files outside the app.

## Permissions the app uses

On iPhone, Stage Sensei asks only for the **microphone**, to record your speeches, and uses it only while you practice.
Reviews still finish if you leave the app, through iOS's background transfers, which need no permission.

On Android:

- **Microphone:** to record your speeches. It is used only while you practice.
- **Notifications (Android 13 and later):** to remind you to practice, if you say yes. Until you finish your first
  speech, Stage Sensei can show one interview question a day, seven at most. It asks for this permission only when you
  tap **Remind me** on the Practice screen or turn on **Practice reminders** in Settings. On Android 12 and earlier,
  where apps may show notifications without asking, the reminders are on until you turn them off with **Stop
  reminders** on a reminder, in Settings, or in Android's settings.
- **Google Play billing:** to buy Pro and restore a purchase.
- **Internet and network state:** to send speeches for review and to know when the network is available.
- **Keep the phone awake, and start after a restart:** so a review started just before you left the app, or
  before the phone restarted, can still finish, and so a practice reminder still comes on its day.
- **Vibration:** for the timing cues during a speech.
- **Install referrer:** added by Firebase, to tell which Google Play listing or campaign led to the install.
- **Biometrics:** listed by Google's sign-in library, which Android uses for saved passwords and passkeys. Stage Sensei
  itself never reads fingerprint or face data.

## Children

Stage Sensei is not meant for children under 13, and we don't knowingly collect their data. If you believe a child has
created an account, email us and we will delete it.

## Changes

If we change how Stage Sensei handles your data, we will update this page and its effective date before the change
takes effect.

## Contact

Value Pattern, [support@valuepattern.com](mailto:support@valuepattern.com)

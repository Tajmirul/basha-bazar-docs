# Privacy Policy — Basha Bazar

**Last updated:** 1 January, 2027

Basha Bazar ("the app", "we") helps people find rental houses ("to-lets") on foot in
Bangladesh. It records the route you walk, lets you pin to-lets you find, and lets you
share what you find with other users.

This policy explains exactly what the app collects, why, where it is stored, who can
see it, and how to delete it.

**Contact:** tajmirul@bashabazar.com
**Developer:** Tajmirul Islam

---

## 1. Data we collect

### Account information

When you sign in with Google we receive and store:

| Data | Why |
|---|---|
| Email address | Identifies your account |
| Name | Shown as the contributor name on to-lets you share publicly |
| Google account identifier | Links your data to your account |
| Your mobile phone number | One account per person, so fake or harmful listings can be traced and a ban on an account holds. Never shown to other users |

There is no other way to use the app — an account is required, and we do not support
anonymous use.

### Contacting you

We may contact you by **email or by your verified phone number** to ask about your experience, collect feedback, or help with a problem, so
we can improve the product. We use these contact details for that purpose only. We do
not send marketing or advertising, and we do not pass your email or phone number to
anyone for their own use. If you would rather not be contacted, tell us at
tajmirul@bashabazar.com and we will stop.

### Phone verification

Before you can use the app you verify a Bangladeshi mobile number. We send a one-time
code to it by SMS through **sms.net.bd**, a Bangladeshi SMS provider, and you enter
the code (on Android the app can read that one message itself; see below). We store:

| Data | Detail |
|---|---|
| Your verified phone number | Kept with your account. One number can verify only one account |
| The codes we sent | Stored only in scrambled (hashed) form, never readable, with when they were sent and how many tries were made. A code expires after 5 minutes |

**Reading the code on Android.** The app uses Google Play services' SMS Retriever,
which passes the app only the one message that carries our code and a tag identifying
this app. The app does **not** get permission to read your other text messages, and
you are not asked for it. You can always type the code instead.

We use your number to verify your account, to protect other users from abuse, and to
contact you about your use of the app (see *Contacting you* below). We do not send you
marketing messages and do not share your number with other users, advertisers or anyone
else except sms.net.bd, which delivers the code.

### Location

| Data | When | Visible to |
|---|---|---|
| Precise location, in the background | Only between you pressing **Start Walk** and **Stop Walk** | Only you |
| Precise location, in the foreground | While the map is open, to show your position | Not stored |
| Location of a to-let | When you pin one | Everyone, if you mark the to-let public |

**Background location.** The app records your walking route so you can see which
streets you have already covered. This happens **only while a walk is active** — never
at other times. An ongoing notification is shown while recording. Recorded routes
("trails") are **private to you**: no other user can see them.

You can use the app without granting background location; you simply will not get
route recording.

### To-let information you enter

When you pin a to-let you may enter rent, contact phone number, number of rooms,
washrooms, balconies, floor, sunlight, gas type, free-text details, and photos.

You choose whether each contribution is **public** (visible to all users) or
**private** (visible only to you).

### Photos

Photos you attach are uploaded and stored. You may also photograph a "To Let" sign so
the app can read the phone number from it — see *Automated phone-number scanning*
below.

### Flat alerts and notifications

If you save a flat alert, we store the area you chose (a point and a radius) and any
limits you set (maximum rent, minimum rooms, who you are renting as, a label). We use it
only to tell you when a matching to-let is pinned. If you allow notifications, we store
a push token for your device so we can send them. Notifications are sent through Expo
and Google's Firebase Cloud Messaging. They never contain anyone's phone number.

### To-lets you open

When you open a to-let that you did not add, we record that you opened it, once per
day. We use this only to show, on the to-let's page, how many different people have
viewed it. **Nobody is ever shown who opened a to-let**, only the number.

### Reports

If you report a to-let, we store the reason you chose and any note you write. Other
users see **how many people reported a to-let and for which reasons** (for example
"Already rented (2)"), so they can judge it. They never see who reported it or the
note.

A **"Wrong number"** report works straight away: the phone numbers on that to-let are
removed from it, and cannot be added back to it. We keep a copy of the removed number
and of who added it, visible only to us, in case the listing was abuse.

### Payment forms on our website

If you pay for Pro (bashabazar.com/pro) or for our flat search service
(bashabazar.com/find-a-flat), we store what you send in the forms: the bKash
transaction id, the payment screenshot, and

- for Pro, your account email,
- for the flat search, your name, mobile number and the flat you need (area, rent,
  rooms, family or bachelor, move-in date and anything else you write). We store this
  when you ask, before any payment, with what we agree on when we call you.

We use it to check the payment, to give you what you paid for and to contact you about
it. Only we can see it. For the flat search we text you a link to your own payment
page: our SMS provider handles that message, and anyone you give the link to can see your
name and the flat you need, but not your number. We never ask for your bKash PIN.

### Device storage

The app keeps a local database on your device holding pending changes that have not yet
been uploaded, so it works offline. This is removed when you uninstall the app.

### Usage analytics and session recording

To understand how the app and our website are used, and where they are confusing or
broken, we use **PostHog**. In the app it collects:

| Data | Detail |
|---|---|
| Screens you open and buttons you tap | Screen name, control name and tap position |
| The actions you take in the app | Signing in, opening a to-let, saving or deleting a contribution, starting and stopping a walk, scanning a phone number, reporting a listing, syncing — each recorded as counts and yes/no flags |
| A recording of your screen while using the app | See the recording details below |
| Device and app information | Device model, operating system version, app version, language |
| Your account id, email and name | So a recording can be linked to your account |

**Screen recordings show the app as you see it, without app-configured masking.**
Recordings sent to PostHog can include:

- photos, including to-let photos and pictures of signs you scan,
- what you type into rent, contact and details, and the note on a report,
- contact phone numbers shown on a to-let's page,
- the name of whoever added a to-let's information,
- your own name and email on your profile, and your phone number when entered,
- the exact coordinates of a to-let you are adding or moving.

Recordings also show labels, buttons, headings, the layout you saw, where you
tapped, and the map as displayed on your screen — which can
reveal the area you were in while using the app.

Structured app events never include a rent amount, a phone number, a photo, free
text you wrote, or your coordinates. Screen recordings can include these when
they are visible in the app. Previously recorded masked content stays masked.

**Our website (bashabazar.com) is recorded too.** On every public page PostHog collects
the pages you open, what you tap, a recording of the page as you see it, your browser
and device type, and your approximate location from your IP address. Nothing is hidden
in these recordings, so they include what you type in our forms: your name, mobile
number, email, the flat you need, and the bKash transaction id and the file name of the
payment screenshot. To recognise you on a later visit, PostHog keeps an identifier in
your browser's cookies and storage.

When you open our website from the app, the visit is linked to your app account. The
flat search page opens inside the app, and is part of the same recording.

We use the analytics only to improve the app and the website. It is never shared with an advertising network
and we do not sell it. Measuring ad installs is a separate thing, described next.

### Advertising and install measurement

We advertise the app on **Meta** (Facebook and Instagram). When someone installs the
app after tapping one of our ads, we need to know which ad brought them — otherwise
there is no way to tell which advertising is worth paying for. For this we use
**AppsFlyer**, a measurement provider. On first launch the app sends AppsFlyer:

- your device's **advertising ID** — a resettable identifier Android gives apps for
  advertising, not your name, email or account,
- device and install information: device model, OS version, Play install referrer,
  country, IP address,
- the fact that the app was installed and opened.

AppsFlyer reports back to us, and to the ad network that showed the ad, that an
install happened and which campaign it came from.

**This measures installs only.** No activity inside the app is sent — not a to-let, a
rent amount, a phone number, a photo, a note, or any location. The app sends
AppsFlyer no events of its own at all, and we have not enabled any.

You can delete or reset your advertising ID, or opt out of ads personalisation, in
Android settings — see section 9.

### Ads shown in the app

The app shows ads, served by **Google AdMob**, to help pay for running it: a small
banner at the top of the map, an ad card on to-let pages and in to-let lists, and
occasionally a full-screen ad — after every few to-lets you open, or when you finish
a walk of 1 km or more. **No ads are shown while a walk is recording.**

To choose and show an ad, and to count views and taps, Google's ads software in the
app collects and sends to Google:

- your device's **advertising ID**,
- your **IP address**, from which Google estimates an **approximate location**
  (roughly the city) — the app never gives Google your GPS location or your route,
- **interactions with the ads** — which ad was shown, whether you tapped it, and
  how long a video ad played,
- device information and diagnostics: device model, OS version, app version, and
  crash or performance information about the ads software.

Google may use this to show you **personalised ads** — ads chosen using what it knows
about your device's interests — unless you opt out (section 9). Google's use of this
data is governed by Google's own privacy policy:
https://policies.google.com/technologies/partner-sites

**Nothing you enter in the app goes to Google for ads** — not a to-let, a rent amount,
a phone number, a photo, a note, a trail, or your account details.

An ad is clearly labelled **"Ad" / "বিজ্ঞাপন"**. Tapping an ad opens the advertiser's
page or store listing; what happens there is the advertiser's responsibility, not
ours.

---

## 2. Phone numbers and other people's information

To-let listings usually contain **a landlord's or caretaker's phone number**, which is
information about a person who is not a user of this app.

By entering such a number and marking the contribution public, you are publishing
someone else's contact details to other users. Only enter contact information that is
already publicly displayed — for example, written on a "To Let" sign visible from the
street — and do not enter it if you have been asked not to share it.

If you are the owner of a phone number published in the app and want it removed,
report the to-let in the app as **"Wrong number"**: the number is removed from it
immediately. You can also contact us at tajmirul@bashabazar.com and we will remove it.

---

## 3. Automated phone-number scanning

If you use the photo-scan feature, the photo is sent to **Google's Gemini API**
(`gemini-3.1-flash-lite`) to extract the phone number from the image. Google processes
the image on our behalf under their API terms.

We store the scanned image, the extracted result, and usage counts, so we can measure
and improve accuracy. These records are **private to your account** and are not shown
to other users.

---

## 4. Who can see your data

| Data | Who can see it |
|---|---|
| Your email and Google account id | Only you and us |
| Your verified phone number | Only you and us |
| Your name | Other users, on to-lets you make public |
| Your recorded walking routes | **Only you** |
| Public to-let contributions and their photos | All users, and anyone using the app's public data |
| Private to-let contributions | Only you |
| Your scan history and scanned images | Only you and us |
| Your usage events and screen recordings | Only you and us (held by PostHog on our behalf) |
| Your flat alerts and push token | Only you and us |
| Which to-lets you opened | Only us. All users see only how many people viewed each to-let |
| Your reports | Only you and us. Other users see only the count per reason |

### When you share a to-let

The app can open your phone's share sheet so you can send a to-let, or the app
itself, to someone else. Nothing is sent until you choose an app and send it, and
what we put in the message is deliberately limited: the rent and room counts, a
Google Maps link to the location, and a link to the app. **The landlord's phone
number is never included** — whoever you send it to can install the app and find
the contact there. Once you send a message, what happens to it is governed by the
app you sent it with, not by this policy.

### An important limitation about photos

Photos are stored in a **publicly readable** storage bucket. File paths are long random
identifiers that cannot be guessed, and the app never shows a private to-let's photos to
another user — but **anyone who obtains the direct URL of a photo can open it**, even if
the to-let is marked private.

Do not attach photos to a private to-let that you would not be willing to have seen if
the link were shared. We intend to close this gap in a future release.

---

## 5. Where your data is stored

Data is stored with **Supabase**, our backend provider, on servers in the
**Tokyo, Japan region (`ap-northeast-1`)**. If you use the app from Bangladesh or
elsewhere, your data is transferred to and stored in Japan.

Sub-processors:

| Provider | Purpose | Data involved |
|---|---|---|
| Supabase | Database, file storage, authentication | All data described above |
| Google (Sign-In) | Authentication | Email, name, account id |
| sms.net.bd | Sending the phone-verification SMS | Your phone number and the one-time code |
| Google (Maps) | Map display | Map requests from your device |
| Google (Gemini API) | Phone-number scanning | Photos you choose to scan |
| Google (Play services, SMS Retriever) | Handing the verification SMS to the app on Android | The one verification message, on your device |
| Expo and Google (Firebase Cloud Messaging) | Delivering notifications | Push token and the notification text |
| PostHog | Usage analytics and session recordings | Visible content of the app and of our website (including photos, listing data, personal details and what you type in our forms), tap positions, events, device and browser info, your account id/email/name |
| AppsFlyer | Measuring which ad produced an install | Advertising ID, device and install information, IP address |
| Meta (Facebook/Instagram) | Reporting installs produced by ads we ran | Advertising ID and the install event, via AppsFlyer |
| Google (AdMob) | Showing ads in the app, measuring and preventing fraud on them | Advertising ID, IP address and approximate location, ad interactions, device info and diagnostics |

We advertise the app on Meta, and share the install measurement described in
section 1 with AppsFlyer and the ad network. The app also shows ads from Google
AdMob, which receives the device and ad data described in section 1 ("Ads shown in
the app"). That is the only data shared for advertising: nothing you enter in the
app, and never your GPS location or route, goes to an ad network. **We do not sell your personal data.** We may publish anonymous aggregate
statistics derived from public contributions — see section 6.

---

## 6. Aggregate statistics

The app's purpose is to map rental availability, so the **public** contributions users
make have value as a picture of the rental market — for example, what people are asking
for a two-bedroom flat in a given area this month.

We may compute, publish, share and sell **aggregate statistics** derived from public
contributions. Examples of what that means:

- median or average asking rent by area, bedroom count and month
- the number of to-lets recorded in an area over a period
- how asking rents change over time

### What aggregate statistics never contain

They are **statistics about groups of listings, not records about people**. They never
include:

- phone numbers or any other contact details,
- photographs,
- free-text details you wrote,
- the exact coordinates or street address of an individual to-let,
- your name, email, account identifier, or any other contributor identity,
- your recorded walking routes, which remain private to you,
- anything from a contribution you marked **private**.

We do not publish a figure computed from fewer than **five** separate contributions, so
that no single listing or contributor can be identified from a published number.

**We do not sell your personal data, your contributions, or your contact list.** This
section covers derived, anonymous numbers only.

### Your control

- A contribution marked **private** is never used. Switch a contribution to private at
  any time and it stops being counted from then on.
- Deleting a contribution removes it from statistics computed afterwards. Figures
  already published cannot be recalled.

### Effective date

This section applies to contributions made **on or after 10 October, 2026**.
Contributions made before that date were collected under a policy that did not permit
this, and are not used for statistics that we publish, share or sell.

---

## 7. Retention

- Data stays until you delete it or delete your account.
- Deleting a to-let contribution removes it, its photos, and its scan records.
- **Deleting a to-let *place* you created also removes contributions other users added
  to that place**, because contributions are attached to the place.
- Local device data is removed when you uninstall the app.
- **Usage analytics and screen recordings are held separately, by PostHog.** Screen
  recordings expire automatically after the retention period set on our PostHog
  project; usage events are kept longer, to compare one release against another.
  These are not removed by deleting a to-let or a trail — see the next section.
- **Install measurement is held separately, by AppsFlyer**, for the retention period
  set on our AppsFlyer account. It is tied to an advertising ID, not to your account,
  so deleting your account does not delete it; resetting your advertising ID breaks
  the link to your device.
- **Ad data is held separately, by Google**, under Google's own retention periods.
  Like install measurement it is tied to an advertising ID, not to your account.

---

## 8. Deleting your data

**In the app:** open **Profile → Delete account**. This permanently deletes your
account, your verified phone number, your to-lets and contributions, your photos,
your recorded routes, and your scan history. It cannot be undone.

**Analytics and screen recordings are not covered by that button.** They live with
PostHog rather than in our database, so deleting your account does not erase them.
Email tajmirul@bashabazar.com and we will delete the analytics profile and recordings
linked to your account.

**By request:** email tajmirul@bashabazar.com, or use the form at
https://tajmirul.github.io/basha-bazar-legal/delete-account. We will confirm your identity and delete your data.

To delete individual items instead, delete the contribution or trail in the app.

---

## 9. Your choices

- **Location permission** — you may deny it, or grant foreground-only. Route recording
  needs the "Allow all the time" setting; the rest of the app works without it.
- **Photo and camera permission** — only requested when you attach or scan a photo.
- **Notifications** — used only for the ongoing notification shown while a walk is
  recording.
- **Public or private** — set per contribution, and changeable afterwards. This is
  also the switch that controls whether a contribution counts towards the aggregate
  statistics described in section 6.
- **Usage analytics and screen recording, in the app and on our website** — there is no
  switch for this yet.
  Email tajmirul@bashabazar.com to be excluded, and we will stop recording your
  sessions and delete what has already been collected.
- **Advertising ID and personalised ads** — Android **Settings → Privacy → Ads**
  lets you delete or reset your advertising ID and opt out of ads personalisation.
  Delete it and install measurement can no longer identify your device, and the ads
  you see in the app are no longer personalised — you still see ads, just not ones
  chosen from your interests. You can also manage Google's ad settings at
  https://myadcenter.google.com.

You can revoke any permission at any time in Android or iOS settings.

---

## 10. Security

Access is controlled per user at the database level, so one user cannot read or modify
another user's private data. Traffic between the app and our backend is encrypted with
HTTPS. Note the photo-URL limitation described in section 4.

No system is perfectly secure, and we cannot guarantee absolute security.

---

## 11. Children

The app is not intended for children. You must be 18 or older to use it. We do not
knowingly collect data from children. If you believe a child has provided us data,
contact tajmirul@bashabazar.com.

---

## 12. Changes

We may update this policy. Material changes will be announced in the app or on the
store listing, and the "Last updated" date above will change.

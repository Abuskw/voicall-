
PRIVACY POLICY
Last updated: 20 dec 2026

This Privacy Policy explains how XEN LIMITED ("Voicall", "we", "us", "our") collects, uses, and protects your personal data when you use the Voicall app.

We comply with the Nigeria Data Protection Act 2023 ("NDPA") and the guidance of the Nigeria Data Protection Commission ("NDPC"). This Policy is written to be read alongside the NDPA.

Calls — end-to-end encryption

Voicall voice calls are end-to-end encrypted using DTLS-SRTP — the standard
WebRTC encryption. The audio of a call is encrypted between your phone and the
other person's phone. Our servers (including the relay servers that forward
encrypted packets when a direct connection is not possible) cannot decrypt the
audio.

We do not record calls. We do store call metadata (who called whom, when, how
long, and the outcome) to provide call history and for abuse handling — the
same as WhatsApp.

1. Who we are (Data Controller)
Data Controller: voicall
RC number: pending
Registered address: pending
Contact: xentechnologieslimited@gmail.com 



2. What we collect
We collect only the data needed to run Voicall:

Category	What we collect	Why
Identity	Your phone number, your chosen name, optional profile photo	Account, calls, display name to other users
Authentication	One-time passwords (OTP) sent by SMS via Termii	To verify your phone number at signup and login
Contacts	Phone numbers from your device's contact list, hashed on your device before upload	To find friends already on Voicall (opt-in)
Call metadata	Caller ID, callee ID, start time, end time, duration, state (accepted, declined, missed, ended)	Call history, safety, blocking, abuse handling
Device	Firebase Cloud Messaging (FCM) token, device platform (Android), app version	To deliver push notifications, including incoming calls
Usage	Basic feature usage (crash reports via Firebase Crashlytics)	To improve the app
We do not collect:

Call audio content — calls are transmitted over WebRTC (encrypted DTLS-SRTP) and are not recorded or stored

Your location

Your government ID (NIN, passport, etc.)

Any data from other apps on your device

## 3. Contacts — how we handle them

When you tap "Allow contacts access":

1. Voicall reads your device's contact list to find friends already on the app
2. Phone numbers are normalised and hashed on your device before upload
3. Only hashes — never raw phone numbers — are sent to our server
4. We return a list of matches (names of friends already on Voicall)
5. Hashes are not stored beyond the request

**Adding contacts:** When you tap "Add contact" in Voicall, we write a new entry to your phone's contact list (the same way WhatsApp does). We need `WRITE_CONTACTS` permission for this. The contact is written to your device — not to our servers. If you already have a contact with the same number, no duplicate is created.

We never upload your contact list in plain form. We never store your contact list on our servers. We never sell your contacts.
4. How we use your data (lawful basis)
Under section 25 of the NDPA, we process your data on these bases:

Purpose	Lawful basis
Account creation and login	Contract — you ask us to provide the service
Calls and call history	Contract — core to the service
Push notifications (including incoming calls)	Contract — necessary to receive calls
Contacts matching	Consent — you tap "Allow contacts access"
Blocking, reporting, abuse handling	Legitimate interest — keeping users safe
Crash reports and debugging	Legitimate interest — fixing bugs
Legal obligations	Legal obligation — if required by NDPC, NCC, or a court
You can withdraw consent for contacts matching at any time by removing the permission in your phone's Settings. Withdrawing does not affect prior processing.

5. Who we share your data with (sub-processors)
We use trusted third-party services. Each is bound by a Data Processing Agreement with us and is required to protect your data under the NDPA. Some of these services operate outside Nigeria — see section 7.

Service	What they do	Where
Termii	Sends SMS one-time passwords	Nigeria
Google Firebase (FCM, Crashlytics)	Push notifications, crash reports	United States
Cloudinary	Stores profile photos	United States / Europe
Render	Hosts our backend API	United States
Neon	Hosts our database (PostgreSQL)	Europe
Upstash	Hosts our Redis cache	Europe
Metered (TURN)	Relays WebRTC audio when a direct connection is not possible	United States / global
We also share data:

When required by law (NDPC, NCC, law enforcement, court order)

To protect users from harm or abuse (e.g. reporting a user to authorities when legally required)

In connection with a sale, merger, or acquisition of our business — you will be notified before data is transferred

We do not sell your personal data.

6. Data retention
Data	How long we keep it
Account (phone, name, photo)	Until you delete your account, then anonymised
Call metadata	90 days after the call ends (longer if there is an active abuse investigation)
Contacts hashes	Not stored beyond the matching request (seconds)
FCM token	Until you delete your account or the token rotates
Crash reports	90 days
OTP records	10 minutes (OTP expiry)
After these periods, data is deleted or anonymised so it can no longer be linked to you.

7. Cross-border transfers
Some of our service providers (Google Firebase, Cloudinary, Render, Neon, Upstash, Metered) are based outside Nigeria — in the United States and Europe.

When we transfer your data to a provider outside Nigeria, we comply with sections 41–42 of the NDPA, which require:

An adequacy decision by the NDPC, or

Appropriate safeguards (standard contractual clauses, binding corporate rules), or

An explicit consent from you, or

Transfer is necessary to perform a contract with you

We rely on appropriate safeguards (the vendor's Data Processing Agreement + standard contractual clauses) for transfers to these providers.

8. Your rights under the NDPA
You have the following rights. To exercise any of them, email xentechnologieslimited@gmail.com:

Right	What it means
Right of access	Ask for a copy of the personal data we hold about you
Right to rectification	Ask us to correct inaccurate data
Right to erasure	Ask us to delete your data ("right to be forgotten"). Use Settings → Delete account for immediate self-service
Right to object	Object to processing based on legitimate interest
Right to restrict processing	Ask us to stop processing your data
Right to data portability	Ask for your data in a machine-readable format
Right to withdraw consent	Withdraw consent for contacts matching or any other consent-based processing
Right to lodge a complaint	Complain to the Nigeria Data Protection Commission (NDPC) — see below
You can delete your account yourself in Settings → Delete account. That action is immediate and does not require a request.

We respond to verified data subject requests within 30 days (or sooner if required by NDPC guidance).

9. How we keep your data safe
We take security seriously. Measures include:

Encryption in transit: HTTPS/TLS for all app-to-server traffic, DTLS-SRTP for WebRTC audio

Encryption at rest: our database provider (Neon) encrypts data at rest

Access control: least-privilege access to production systems; API keys stored in environment variables, never in the app

Data minimisation: we collect only what we need

No call recording: we cannot leak what we do not store

Token rotation: API keys, JWT secrets, and FCM tokens are rotated regularly

No system is 100% secure. If you believe your account has been compromised, contact us immediately at xentechnologieslimited@gmail.com.

10. Breach notification
If a data breach occurs that poses a risk to your rights and freedoms, we will notify:

The NDPC within 72 hours of becoming aware of the breach, as required by section 40 of the NDPA

You, as soon as reasonably practicable, if the breach is likely to result in high risk to your rights

11. Children
Voicall is not directed to children under 18. We do not knowingly collect personal data from anyone under 18 without parental consent.

If you believe a child under 18 has created an account, contact us at xentechnologieslimited@gmail.com and we will delete it.

12. Cookies and tracking
The Voicall Android app does not use cookies.

We do not embed advertising SDKs or third-party trackers. Firebase Crashlytics collects crash diagnostics only — it is not used for advertising.

13. Changes to this Privacy Policy
We will post any changes at https://voicall.ng/privacy and update the "Last updated" date. If we make material changes, we will:

Notify you in the app or by SMS

Give you 30 days to object where required by the NDPA

Continued use after the effective date means you accept the updated Policy.

14. Complaints to the NDPC
If you are unhappy with how we handle your data, you have the right to lodge a complaint with the Nigeria Data Protection Commission:

Nigeria Data Protection Commission
Website: https://ndpc.gov.ng
Email: info@ndpc.gov.ng
Address: 1919 Cadastral Zone C06, Mbora District, Opposite Efab City Estate Life Camp, FCT, Abuja.

We ask that you contact us first at xentechnologieslimited@gmail.com so we can try to resolve the issue.

15. Contact
Data Controller: voicall
Email: xentechnologieslimited@gmail.com
Address: no 3 tudun wada 

---
layout: default
title: Authentication — How OTP Verification Works
---

# Authentication — How VoiceCall Verifies Users

**VoiceCall uses SMS One-Time Password (OTP) verification for user authentication.** Every new user and every returning user verifies their phone number with a 6-digit code sent via SMS before they can access the app.

This page explains exactly how OTP verification is used in the VoiceCall app.

---

## Why OTP is used

VoiceCall accounts are tied to a **phone number**. Before a user can log in or use VoiceCall, we verify that they own that phone number by sending a **6-digit One-Time Password** (OTP) via SMS.

**OTP is used for:**

- **Account creation** — a new user verifies their phone number on sign-up
- **Login** — a returning user verifies their phone number each time they log in on a new device
- **Account security** — prevents unauthorised access to a phone number by someone else

**OTP is NOT used for:**

- Marketing or promotional messages
- Bulk messaging
- Notifications (call alerts are sent via push notification, not SMS)

**Our messages are transactional only.** The OTP SMS is sent only in response to the user's own request — during sign-up or login.

---

## The OTP flow — step by step

### Step 1 — User opens VoiceCall and enters their phone number

The user opens the VoiceCall app on their Android phone and enters their Nigerian phone number.

![Phone number entry screen](https://abuskw.github.io/voicall-docs/images/01-phone-entry.png)

### Step 2 — VoiceCall generates a 6-digit OTP

Our backend receives the phone number and generates a random 6-digit numeric code. The code is stored in a secure cache with a **5-minute expiry** and a limit of **3 verification attempts** per code.

### Step 3 — The OTP is sent via SMS (Termii)

Our backend sends the 6-digit code to the user's phone number via **Termii**, our SMS gateway.

**Example SMS:**

> *Your VoiceCall verification code is 482913. It is valid for 5 minutes. Do not share it with anyone.*

The SMS is sent from our registered **Sender ID: VoiceCall**.

### Step 4 — User enters the OTP in the VoiceCall app

The user receives the SMS and enters the 6-digit code in the VoiceCall app.

![OTP entry screen](https://abuskw.github.io/voicall-docs/images/02-otp-entry.png)

### Step 5 — VoiceCall verifies the OTP

Our backend verifies the code the user entered against the code that was sent.

- **Correct code** → user is authenticated → login succeeds
- **Wrong code** → login is rejected
- **Expired code** (after 5 minutes) → rejected
- **Too many wrong attempts** → rejected

### Step 6 — User is logged in

After successful verification, the user is logged in and can use VoiceCall — make and receive voice calls.

![Home screen](https://abuskw.github.io/voicall-docs/images/03-home.png)

---

## Security features of OTP verification

- **6-digit numeric code** — one-time use only
- **5-minute expiry** — codes cannot be reused
- **3 verification attempts** — the code is invalidated after 3 wrong attempts
- **Rate limiting** — users cannot request unlimited OTPs (cooldown between requests)
- **Server-side validation** — codes are verified on our backend, not the app
- **No codes are stored in the app** — the app never sees the correct code

---

## What the SMS looks like

**Sender ID:** `VoiceCall`  
**Message type:** Transactional OTP  
**Message text:**

> Your VoiceCall verification code is XXXXXX. It is valid for 5 minutes. Do not share it with anyone.

- Only **one SMS per login request**
- No marketing, no promotions, no bulk messages
- Not sent unless the user actively requests it during sign-up or login

---

## How this use case aligns with Termii's Sender ID registration

VoiceCall is applying for a **Sender ID** to be used **only** for transactional OTP messages:

| Purpose | SMS sent |
|---|---|
| User creates account (phone verification) | ✅ One 6-digit OTP |
| User logs in on new device | ✅ One 6-digit OTP |
| Marketing or promotions | ❌ **Never** |
| Bulk messaging | ❌ **Never** |
| Notifications | ❌ **Never** |

**The Sender ID is used exclusively for OTP authentication.**

---

## Contact

**Xen Limited**  
**Email:** xentechnologies@gmail.com  
**Phone:** 08132048409  
**Address:** no 3 tudun wada,katsina, Nigeria

---

## Legal

- [Terms of Service](https://voicall.com.ng/terms)
- [Privacy Policy](https://voicall.com.ng/privacy)
- [About Us](https://voicall.com.ng/about)
- [Products & Services](https://voicall.com.ng/products)
- [Contact](https://voicall.com.ng/contact)

---

*VoiceCall is a product of Xen Limited — Nigeria*

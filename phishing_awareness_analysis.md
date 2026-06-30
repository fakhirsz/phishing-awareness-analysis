# Phishing Awareness Analysis
**DecodeLabs Industrial Training Kit — Project 3**

## Goal
Analyze sample emails/messages to identify phishing attempts, list the red flags present in each, and explain why each message is unsafe — then package the findings into a reusable, non-expert triage checklist and decision tree.

---

## Sample 1: Fake IT Password Reset

```
From: IT Security <support@logins-updates.com>
To: employee@company.com
Subject: FW: Urgent Your Account Security Alert

Your account password expires in 24 hours.
Click below immediately to avoid being locked out of all
company systems.

[Reset Password Now]

Do not ignore this message. Failure to act will result in
permanent loss of access.

IT Security Team
```

### Red flags identified

| # | Red Flag | Why it matters |
|---|---|---|
| 1 | **Sender-domain mismatch** | The display name says "IT Security" but the actual address is `logins-updates.com` — not the company's real domain. This is exactly the display-name spoofing pattern attackers rely on. |
| 2 | **Artificial urgency** | "24 hours," "immediately," "permanent loss of access" — manufactured time pressure designed to trigger a fight-or-flight response and short-circuit careful thinking. |
| 3 | **Fake forwarded chain** | The `FW:` prefix implies this was forwarded, but the recipient was never part of an earlier conversation — a common trick to make a cold email look like an internal thread. |
| 4 | **Generic call-to-action button** | "Reset Password Now" hides the real destination URL behind a button — the recipient can't see where they're actually being sent without hovering/inspecting first. |
| 5 | **Authority + fear combo** | Impersonates an internal department (IT) and threatens a negative consequence (lockout) — classic authority/fear cognitive triggers. |

### Why it's unsafe
This message combines display-name spoofing with urgency and authority pressure to push the recipient into clicking a credential-harvesting link before they think to verify the sender. The "FW:" tag and threat of lockout are specifically designed to bypass the recipient's normal skepticism.

### Triage verdict
**Malicious → Block domain & escalate to IT/security team.**

---

## Sample 2: CEO Wire Transfer Request (Business Email Compromise)

```
From: CEO Name <ceo.urgent@executive-update.com>
To: finance@company.com
Subject: IMMEDIATE ACTION REQUIRED: Transfer Authorization

I'm in a closed-door meeting and can't talk. I need you to
process a wire transfer for a vendor payment today. This is
time-sensitive and strictly confidential — please don't
discuss with anyone else on the team, including [CFO name].

I'll send account details shortly. Please confirm you can
process this now.

Sent from my iPhone
```

### Red flags identified

| # | Red Flag | Why it matters |
|---|---|---|
| 1 | **True domain spoofing / lookalike domain** | `executive-update.com` is not the company's real domain — a classic combosquatting pattern (legitimate-sounding word + brand context, but the wrong root domain). |
| 2 | **Urgent bypass request** | Explicitly asks the recipient to skip standard procedure ("process this now," time-sensitive). |
| 3 | **Demand for secrecy** | "Don't discuss with anyone else" — a major red flag, since legitimate financial requests are never confidential from internal stakeholders. |
| 4 | **Plausible excuse for unavailability** | "Can't talk, in a meeting" preemptively blocks the recipient's natural instinct to call and verify. |
| 5 | **"Sent from my iPhone" signature** | A common technique to explain away typos, brevity, and the absence of a standard email signature/footer. |

### Why it's unsafe
This is a textbook whaling/BEC (Business Email Compromise) attempt — it impersonates executive authority to bypass financial controls, asks for secrecy (which legitimate business processes never require), and preemptively shuts down the verification channel (a phone call) that would normally catch the fraud. This pattern matches real-world cases like the $100M Quanta Computer impersonation that hit Google and Facebook.

### Triage verdict
**Malicious → Do not action. Verify via a known phone number (not one provided in the email) before any transfer. Escalate to security team.**

---

## Sample 3: "Account Activity" Smishing (SMS)

```
From: +1 (302) 555-0199
Your bank account has unusual activity. Verify your identity
now to prevent suspension: bank-secure-verify.com/login

Reply STOP to opt out.
```

### Red flags identified

| # | Red Flag | Why it matters |
|---|---|---|
| 1 | **Lookalike domain** | `bank-secure-verify.com` is not the bank's real domain — adding "secure" and "verify" to sound trustworthy is a classic combosquatting tactic. |
| 2 | **Unsolicited SMS from an unfamiliar number** | Banks typically don't send unsolicited security links via SMS from generic numbers. |
| 3 | **Urgency + fear** | "Unusual activity," "prevent suspension" — manufactured threat of financial loss. |
| 4 | **Mobile-targeted delivery (smishing)** | Sent via text specifically because mobile screens make it harder to inspect a full URL before tapping. |
| 5 | **Fake legitimacy cue** | "Reply STOP to opt out" mimics legitimate marketing compliance language to seem like a real automated system. |

### Why it's unsafe
This is a smishing attempt designed to exploit the fact that mobile users are less likely to scrutinize URLs carefully and more likely to tap a link reflexively when financial fear is triggered.

### Triage verdict
**Suspicious → Do not click. Verify directly through the bank's official app or by calling the number on the back of your card.**

---

## The Phishing Triage Checklist (Non-Expert Version)

A quick reference anyone — technical or not — can use when a message feels "off."

### Step 1: PAUSE
- Stop interacting with the message the moment you notice **urgency, fear, authority, or curiosity** being used to pressure you.
- Apply the Five-Minute Rule: wait before clicking, replying, or downloading anything.

### Step 2: Check the basics
- [ ] Does the **sender's actual email address** match the organization it claims to be from? (Check the full address, not just the display name.)
- [ ] Is there **unexplained urgency** ("act now," "24 hours," "immediately")?
- [ ] Does it ask you to **bypass normal procedure** or keep something **secret**?
- [ ] Does it request **passwords, MFA codes, or payment details** via email/text?
- [ ] Are there **misspellings in the domain** (e.g., `amaz0n.com`) or an unusual subdomain structure?
- [ ] Are there **unexpected attachments** or uncommon file types (`.iso`, `.js`, `.scr`)?
- [ ] Is this a **QR code** or **link** you weren't expecting?

If you checked **any** box above, treat the message as suspicious.

### Step 3: VERIFY
- Confirm the request through a **separate, known channel** — call a phone number you already have on file (not one provided in the message), or message the person directly through an internal tool like Slack/Teams.
- Never verify by replying to the suspicious message itself or calling a number it provides.

### Step 4: REPORT
- Use your organization's official phishing-report button/plugin if available.
- **Do not just delete it** — reporting allows the security team to purge the same threat from other employees' inboxes.

---

## Decision Tree

```
                    Incoming Suspicious Email
                              │
              ┌───────────────┼───────────────┐
              │               │               │
            SAFE          SUSPICIOUS       MALICIOUS
   (sender verified,    (some red flags,  (clear spoofing,
    no red flags)      unclear intent)    credential theft,
              │               │            financial fraud)
              │               │               │
            CLOSE        WARN USER      BLOCK & ESCALATE
        (no action      (notify IT/      (report to security
         needed)       security team,    team immediately,
                       avoid clicking     block sender domain,
                       until verified)    do not action request)
```

**Rule of thumb:** every triage event must end in one of these three definitive actions — never leave a flagged message unresolved.

---

## Key Takeaways

1. **Phishing exploits people, not just systems.** Roughly 80% of security breaches involve a phishing component — no firewall can fully compensate for a rushed click.
2. **Sender names are not proof of identity.** Always check the actual email address/domain, not the friendly display name.
3. **Urgency and secrecy are themselves red flags.** Legitimate requests rarely demand instant action or confidentiality from internal colleagues.
4. **Verification must use a separate channel.** Never use contact information provided within the suspicious message itself.
5. **Reporting beats deleting.** A reported phishing email helps protect the entire organization, not just the individual recipient.

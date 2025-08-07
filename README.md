# Phishing Email Detection & Analysis - Google Meet Phishing Simulation
Elevate labs cybersecurity internship task-2: Analyze a Phishing Email Sample

This repository contains my findings and analysis of a **simulated phishing email** campaign created for educational purposes using [GoPhish](https://getgophish.com/). The goal was to understand and identify common phishing traits using a **controlled, local environment**.

## Objective
To fulfill the following tasks as part of my phishing email analysis assignment:
1. Obtain and analyze a phishing email.
2. Detect spoofing techniques.
3. Analyze email headers.
4. Identify suspicious links/attachments.
5. Detect urgency/threat language.
6. Check for mismatched URLs.
7. Spot spelling/grammar errors.
8. Summarize phishing indicators.
   
## Setup and Approach
- **Phishing Simulation Tool:** [GoPhish](https://getgophish.com/)
- **Theme of Attack:** Fake Google Meet invitation.
- **Landing Page:** A fake login form requesting credentials.
- **Email Sending:** Configured using Gmail SMTP and sent to another Gmail account.
- **Email Header Analysis Tool:** [Google MessageHeader Analyzer](https://toolbox.googleapps.com/apps/messageheader/)
- **Target System:** Same local machine (Windows host) for both GoPhish and testing.
  
> Note: This simulation was conducted in a closed environment, purely for **educational and awareness** purposes.

## Email Analysis Findings

### 1. Spoofing Check:
- The display name (Admin) was used deceptively to mimic authority, while the actual address is clearly not official or associated with Google Meet.

### 2. Header Analysis:
- Full email headers analyzed via Google’s MessageHeader tool.
- Although the message appears legitimate due to Gmail signatures and encryption, the use of a personal Gmail account with a misleading display name is a red flag.

### 3. Suspicious Links:
- "Join Now" button contained a URL redirecting to a fake landing page.
- Hovering over the link revealed a suspicious domain (`http://<local-ip>:8080/...`), not related to Google.

### 4. Urgency/Threatening Language:
- The email subject/body emphasized urgency:
- Subject and body imply the call is "happening now".
This creates pressure to act quickly without verifying authenticity.

### 5. Mismatched URLs:
- Text showed a Google Meet-like invite.
- Hover preview revealed a non-Google link.

### 6. Grammar and Spelling:
- No major spelling or grammar errors. The language and structure seem professional, which makes it harder to detect.

## Screenshots Included
- Email screenshot (received Gmail)
- Hover link preview
- Message Header Analysis output
- Fake landing page
- GoPhish campaign setup

## Summary: Phishing Traits Identified
| Trait                   | Observed  | Details                                           |
| ----------------------- | --------  | -------------------------------------------------- |
| Spoofed sender          | ✅        | Used “Admin” as display name to appear trustworthy |
| Suspicious URL          | ✅        | Mismatch between shown and actual link             |
| Header anomalies        | ⚠️        | Headers seem legit, but personal Gmail used        |
| Urgent language         | ✅        | “Happening now” induces quick action               |
| Mismatched links        | ✅        | Hover reveals a different URL                      |
| Spelling/grammar issues | ❌        | Content is clean and grammatically correct         |
| Credential request      | ✅        | Fake login page on landing                         |




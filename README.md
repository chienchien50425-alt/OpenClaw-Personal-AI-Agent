# OpenClaw-Personal-AI-Agent

<div align="center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/723b095f-72c5-4109-b306-9ac0a7685467" />
</div>

A self-hosted, autonomous AI agent built on the OpenClaw framework. It runs on a free-tier AWS EC2 instance, is powered by Google Gemini Flash, and is controlled through WhatsApp.

It does two things for me: it teaches me one data-visualization concept each morning at 7am (box plot, histogram, and so on), and it keeps my calendar in sync by reading my event emails and creating the matching Google Calendar events upon my request.

---

## What it does
 
### 1. Daily visualization lesson (7:00 AM)
 
Every morning at 7am, the agent sends me a lesson on a data-visualization concept over WhatsApp, for example a box plot one day, a histogram the next.
 
- **Delivery:** WhatsApp message
- **Schedule:** 7:00 AM daily
- **Scheduling mechanism:** OpenClaw's **heartbeat** feature (a recurring task defined in the agent's `HEARTBEAT.md` file. The agent wakes on each heartbeat tick, reads the instruction, and sends the lesson.)
- **Content source:** The lesson is produced by the Gemini Flash model when the heartbeat task runs, following the instruction in `HEARTBEAT.md` and update the `Lesson Log.md`.
 
The agent has its own Gmail that receives my events emails, reads the appointment details, and creates or updates the matching events in Google Calendar.
 
- **Trigger:** Upon my request
- **Action:** The agent extracts the date/time and adds/updates the event in Google Calendar
- **Integrations used:** Gmail + Google Calendar
- **Mechanism:** A **Google API connection** configured directly (Gmail + Google Calendar APIs), giving the agent authorized access to read the inbox and write calendar events.
---
 
## Architecture
 
| Layer | Choice | Why |
|-------|--------|-----|
| **Compute** | AWS EC2, free tier | Isolated from my personal laptop. Keeps hosting cost at $0 |
| **OS** | Ubuntu (64-bit ARM) | OpenClaw runs best on Ubuntu |
| **Instance** | T4G (ARM) | Explicitly free-tier eligible; avoids surprise billing |
| **AI model** | Google Gemini Flash | Use Gemini API, fast and free |
| **Interface** | WhatsApp | Receive the daily lesson and control the agent from a phone |
| **Integrations** | Gmail, Google Calendar | Google APIs via OAuth |
---

## Security & Isolation

### Isolation from personal devices
- **Runs on AWS EC2.** This serves two purposes: the agent can run 24/7, and its execution environment is kept separate from my personal computer, minimizing the agent's access to my own device.
### Isolation from personal accounts
- **A newly created Google account for OpenClaw.** The agent uses its own separate Google account rather than my personal one. The mail and calendar it reads and writes are therefore fully separated from my private email.
### Access control
- **Tightened EC2 security groups.** The security groups are configured to allow only necessary traffic, rather than relying on AWS's broader defaults.
### Cost safeguards
- **Free-tier resources only.** The free-tier-eligible T4G instance was chosen so the deployment can't incur charges.
- **$1 billing alert.** AWS billing is set to notify me if spend exceeds $1, giving an early warning in case a unexpected paid occurs.

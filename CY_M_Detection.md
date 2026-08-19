# The Average Breach Goes Undetected for Months. Not Because the Attack Was Sophisticated — Because Nobody Was Looking.

> **SECURITY OPERATIONS · LOGGING · DETECTION**

*Teams invest heavily in preventing intrusions and almost nothing in noticing one. The result is an entirely predictable failure mode: the attacker gets in through something ordinary, moves around unhurried for weeks, and is eventually discovered by an outside party. Here is what you would need to log, and watch, to break that pattern.*

---

**Security Researcher · Penetration Tester**  
Tarun Jaswani is an independent security researcher and penetration tester with over five years in offensive security, 100+ accepted vulnerability reports, and Hall of Fame recognition from Google, Zoho, TripAdvisor and Adafruit. He writes about security for the people who have to build and defend real systems.

---

## Contents

- [Why Prevention Alone Guarantees This Outcome.](#why-prevention-alone-guarantees-this-outcome)
- [What You Actually Need to Be Logging.](#what-you-actually-need-to-be-logging)
- [Logging Is Not Detection. This Is Where Most Teams Stop.](#logging-is-not-detection-this-is-where-most-teams-stop)
- [Retention, and the Mistake That Ruins Investigations.](#retention-and-the-mistake-that-ruins-investigations)
- [A Realistic Starting Point for a Small Team.](#a-realistic-starting-point-for-a-small-team)

---

**Ask a team how they would know if they had been breached, and watch what happens.** There is usually a pause. Then someone mentions the firewall, or the endpoint agent, or a compliance tool that generates a monthly report. What is rarely described is a specific person looking at a specific signal on a specific cadence, with a defined idea of what abnormal looks like. That absence — not the absence of controls — is why intrusions run for so long before anyone notices.

🔗 [About.me](https://about.me/tarun_jaswani)

Prevention gets the budget because prevention is what vendors sell and what auditors check. Detection gets neglected because it is unglamorous, generates noise, and requires someone to own it every day rather than once a quarter. And attackers have noticed.

🔗 [Lessons Every Cybersecurity Engineer Learns From Real World Web Applications](https://dev.to/tarun_jaswani_e9a4c1020df/lessons-every-cybersecurity-engineer-learns-from-real-world-web-applications-4pn1)

## Why Prevention Alone Guarantees This Outcome.

Prevention has to succeed every single time. An attacker has to succeed once. That asymmetry is not a slogan, it is arithmetic, and it means the honest planning assumption is not whether something gets through but when.

A team that has assumed prevention will hold has no reason to build detection, which means the first successful intrusion is also an undetected one. The attacker then gets the most valuable thing in any compromise: unhurried time. Time to enumerate, escalate, establish persistence and locate what is worth taking. Almost all the damage in a serious breach happens during that quiet period, not at the moment of entry.

🔗 [Why Identity Is The New Security Perimeter](https://dev.to/tarun_jaswani_e9a4c1020df/why-identity-is-the-new-security-perimeter-29c6)

> [!IMPORTANT]
> **The reframe**
>
> You cannot investigate what you never recorded, and you cannot respond to what nobody noticed. Detection is not a nice-to-have layered on top of prevention. It is what converts an eventual, inevitable intrusion from a catastrophe into an incident.

## What You Actually Need to Be Logging.

- Authentication events — successes as well as failures. Failures alone miss the attack that worked. A successful login from a new country, at an unusual hour, on an account that never travels is the signal, and it only exists if you log successes.
- Privilege changes. Any account gaining admin rights, any role assignment, any permission grant. Escalation is a mandatory step in almost every serious intrusion, and it is one of the most reliably detectable.
- Data access at volume. A user who normally reads twenty records reading two hundred thousand is the clearest exfiltration signal available, and it is invisible unless access is logged with counts.
- Outbound network connections from servers. Servers talk to a predictable set of destinations. A new outbound connection from a production host to an unfamiliar address is worth an alert.
- Configuration and infrastructure changes. Security group edits, storage bucket permission changes, new API keys, new service accounts. These are how persistence is established.
- Application-level security events. Failed authorisation attempts, input validation rejections, rate-limit triggers. Your application sees things the network layer never will.

🔗 [Secure Coding Starts Before The First Line Of Code](https://dev.to/tarun_jaswani_e9a4c1020df/secure-coding-starts-before-the-first-line-of-code-4gbl)

## Logging Is Not Detection. This Is Where Most Teams Stop.

Plenty of organisations log all of the above and still miss intrusions for months, because logs that nobody reads are an archive rather than a control. Turning logs into detection needs four things that are usually missing:

1. Centralisation. Logs scattered across hosts, cloud consoles and application databases cannot be correlated. An attacker's activity is only obvious when authentication, privilege and network events sit in one place on one timeline.
2. Tamper resistance. An attacker with host access will clear local logs. Ship logs off the host as they are written, to a destination the host cannot modify. Locally-stored logs are evidence right up until they matter.
3. A defined normal. An alert is a deviation from expected behaviour, so someone has to write down what expected behaviour is. Which service accounts talk to which systems, at what volume, during which hours.
4. A named owner and a cadence. A specific person reviewing specific signals on a specific schedule. Detection without an owner degrades into an unread dashboard within a month.

🔗 [Why Web2 Security Still Matters In An Ai Driven World](https://dev.to/tarun_jaswani_e9a4c1020df/why-web2-security-still-matters-in-an-ai-driven-world-16ii)

## Retention, and the Mistake That Ruins Investigations.

When an intrusion is finally discovered, the first question is how long it has been going on. Answering it requires logs from before the discovery date — often well before. A team retaining thirty days of logs, investigating an intrusion that began four months ago, cannot reconstruct what happened. They know they were breached and will never know the scope.

That gap has real consequences beyond frustration: it determines what you can tell customers, what you must assume was taken, and what you can defend in a regulatory conversation. Retention length is a security decision, not a storage decision, and it should be set against how long an intrusion could plausibly go unnoticed rather than against the cheapest tier.

🔗 [Attackers Do Not Break Your Password Anymore They Take Over Your Account Recovery](https://dev.to/tarun_jaswani_e9a4c1020df/attackers-do-not-break-your-password-anymore-they-take-over-your-account-recovery-506l)

## A Realistic Starting Point for a Small Team.

1. Centralise authentication logs first. Highest signal, lowest effort, and it covers the most common entry paths.
2. Alert on three things to begin with: successful login from a new geography, any privilege escalation, and any new outbound destination from a production server. Three good alerts beat forty ignored ones.
3. Ship logs off-host immediately, to somewhere the host cannot write to.
4. Set retention to at least twelve months for authentication and access logs. This is the single cheapest decision that most improves a future investigation.
5. Assign one owner and a weekly fifteen-minute review. Not a project. A recurring habit.
6. Test the pipeline by generating a real event — escalate a test account, connect to an unusual destination — and confirm the alert fires. Untested detection is assumed detection.

🔗 [bounty targets data](https://github.com/tarunjaswani/bounty-targets-data)

🔗 [GitHub profile](https://github.com/tarunjaswani)

> ### Breaches run for months not because attackers are brilliant but because nobody was watching. Prevention has to work every time; an attacker needs one success. What separates an incident from a catastrophe is the time between compromise and discovery — and that time is decided entirely by what you logged, whether it was centralised and tamper-resistant, whether anyone defined normal, and whether a named person actually looked.
>
> — **Tarun Jaswani**

🔗 [LinkedIn](https://www.linkedin.com/in/tarun-jaswani-a85b55401/)

🔗 [X / Twitter](https://x.com/TJaswani7857)

---

## References & Profiles

| Resource | Link |
|---|---|
| About.me | https://about.me/tarun_jaswani |
| Lessons Every Cybersecurity Engineer Learns From Real World Web Applications | https://dev.to/tarun_jaswani_e9a4c1020df/lessons-every-cybersecurity-engineer-learns-from-real-world-web-applications-4pn1 |
| Why Identity Is The New Security Perimeter | https://dev.to/tarun_jaswani_e9a4c1020df/why-identity-is-the-new-security-perimeter-29c6 |
| Secure Coding Starts Before The First Line Of Code | https://dev.to/tarun_jaswani_e9a4c1020df/secure-coding-starts-before-the-first-line-of-code-4gbl |
| Why Web2 Security Still Matters In An Ai Driven World | https://dev.to/tarun_jaswani_e9a4c1020df/why-web2-security-still-matters-in-an-ai-driven-world-16ii |
| Attackers Do Not Break Your Password Anymore They Take Over Your Account Recovery | https://dev.to/tarun_jaswani_e9a4c1020df/attackers-do-not-break-your-password-anymore-they-take-over-your-account-recovery-506l |
| bounty targets data | https://github.com/tarunjaswani/bounty-targets-data |
| GitHub profile | https://github.com/tarunjaswani |
| LinkedIn | https://www.linkedin.com/in/tarun-jaswani-a85b55401/ |
| X / Twitter | https://x.com/TJaswani7857 |

---

**Tags:** `#Cybersecurity` · `#Detection` · `#Logging` · `#IncidentResponse` · `#BlueTeam` · `#TarunJaswani` · `#InfoSec` · `#Monitoring` · `#SecOps` · `#Forensics`

<sub>Written by Tarun Jaswani. Educational content — not professional advice.</sub>

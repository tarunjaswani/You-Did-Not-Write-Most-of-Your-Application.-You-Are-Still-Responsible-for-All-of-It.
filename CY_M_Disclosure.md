# I Have Submitted Over 100 Accepted Vulnerability Reports. The Technical Finding Is the Easy Part.

> **VULNERABILITY DISCLOSURE · BUG BOUNTY · RESEARCH**

*Most people entering security research assume the hard skill is finding the bug. After a hundred accepted reports across programmes including Google, Zoho, TripAdvisor and Adafruit, the pattern is clear: finding is a skill you build in months. Reporting well — clearly, reproducibly, with the impact demonstrated rather than asserted — is what determines whether the finding matters.*

---

**Security Researcher · Penetration Tester**  
Tarun Jaswani is an independent security researcher and penetration tester with over five years in offensive security, 100+ accepted vulnerability reports, and Hall of Fame recognition from Google, Zoho, TripAdvisor and Adafruit. He writes about security for the people who have to build and defend real systems.

---

## Contents

- [What a Triager Is Actually Doing.](#what-a-triager-is-actually-doing)
- [What Belongs in Every Report.](#what-belongs-in-every-report)
- [The Ethical Line, and Why It Is Not Negotiable.](#the-ethical-line-and-why-it-is-not-negotiable)
- [What Consistency Actually Produces.](#what-consistency-actually-produces)
- [Advice for Anyone Starting.](#advice-for-anyone-starting)

---

**A vulnerability that cannot be reproduced does not get fixed. It gets closed.** This is the thing nobody tells new researchers. You spend a week on a target, find something genuinely serious, write it up in twenty minutes because the hard part is done, and the report gets marked informative or not reproducible. The bug was real. The report failed. And from the triager's side the two are indistinguishable, because all they have is what you wrote.

🔗 [About.me](https://about.me/tarun_jaswani)

After more than a hundred accepted reports, the clearest lesson is that discovery and disclosure are separate skills, and only one of them is taught. Almost every tutorial covers finding. Almost none covers what happens next — which is the part that decides whether anything gets fixed.

🔗 [Lessons Every Cybersecurity Engineer Learns From Real World Web Applications](https://dev.to/tarun_jaswani_e9a4c1020df/lessons-every-cybersecurity-engineer-learns-from-real-world-web-applications-4pn1)

## What a Triager Is Actually Doing.

Understand the other side and reporting gets much easier. A triager works through a queue that contains a small number of genuine findings and a large volume of scanner output, duplicates, out-of-scope submissions and misunderstandings. They have limited time per report. They are looking for a reason to move on.

Your report is competing for attention against that queue. Every ambiguity you leave is work you have transferred to someone with less context than you and less time than you. The reports that get fixed fastest are the ones that make the triager's job trivial — not the ones with the most impressive technique.

## What Belongs in Every Report.

1. A one-line summary at the top stating the vulnerability class, the affected component and the impact. The triager should know what they are dealing with before the first scroll.
2. Exact reproduction steps, numbered, starting from a clean state. Include the account type needed, the exact URL, the exact payload, and what a fresh reader must set up first. Assume they know the application less well than you do.
3. The actual request and response, not a description of them. Paste the raw HTTP where relevant. A screenshot of a browser is weaker evidence than the request that produced it.
4. Impact demonstrated rather than claimed. Do not write that an attacker could access other users' data — show a request that returns another account's data, with the identifiers redacted. The difference between claimed and demonstrated impact is usually the difference between medium and high severity.
5. Scope discipline. State plainly what you did and did not do. If you stopped before extracting data, say so. Restraint documented is restraint credited.
6. A remediation suggestion, briefly. You do not need to design their fix, but naming the class of correct fix signals you understand the root cause rather than just the symptom.

🔗 [Secure Coding Is More Than Fixing Vulnerabilities](https://dev.to/tarun_jaswani_e9a4c1020df/secure-coding-is-more-than-fixing-vulnerabilities-32jl)

🔗 [Vulnerabilities notes](https://github.com/tarunjaswani/Vulnerabilities-notes)

> [!IMPORTANT]
> **The single highest-leverage habit**
>
> Reproduce your own finding from a completely clean state before submitting — new browser profile, new account, no cached session. Roughly half of not-reproducible verdicts are caused by a state the researcher had and never mentioned.

## The Ethical Line, and Why It Is Not Negotiable.

Security research operates on permission. The programme scope is the permission, and stepping outside it converts research into unauthorised access regardless of intent. This is not a technicality — it is the entire legal basis on which this work is done.

- Stay inside declared scope. If a domain is not listed, it is not authorised, however tempting the finding looks.
- Prove access without abusing it. Demonstrating that you can read one record is sufficient. Extracting a database is not proof of a finding, it is a separate offence.
- Never pivot to third parties. A vulnerability that allows access to another company's data does not extend your authorisation to that company.
- Do not test destructively on production. Deleting data to prove you can delete data harms real users and ends programmes.
- Respect the disclosure timeline you agreed to. Publishing before a fix ships, to accelerate a slow response, puts users at risk to make a point.

🔗 [Why Identity Is The New Security Perimeter](https://dev.to/tarun_jaswani_e9a4c1020df/why-identity-is-the-new-security-perimeter-29c6)

## What Consistency Actually Produces.

A hundred accepted reports is not a hundred brilliant discoveries. It is a large number of ordinary findings — access control gaps, misconfigured headers, injection in overlooked parameters, logic flaws in flows nobody re-tested after a redesign — reported clearly enough to be actioned.

The findings that recur most are unglamorous. Authorisation checked at the interface but not the endpoint. Export functions that trust stored input. Cross-origin policies loosened during development and never tightened. Identity boundaries that assume the client will behave. None of these require novel technique. They require looking carefully at the places everyone stops looking.

🔗 [CORS Misconfiguration](https://github.com/tarunjaswani/CORS-Misconfiguration)

🔗 [CSV Injection](https://github.com/tarunjaswani/CSV-Injection)

🔗 [XSS](https://github.com/tarunjaswani/XSS)

## Advice for Anyone Starting.

1. Pick one vulnerability class and go deep before going broad. Understanding access control thoroughly is worth more than surface familiarity with twenty classes.
2. Read disclosed reports on public programmes. Seeing how accepted reports are written teaches disclosure faster than any tutorial.
3. Keep structured notes on everything you test. Findings often emerge from patterns across targets rather than from a single session.
4. Expect duplicates and do not take them personally. Being second on a valid finding means your methodology works.
5. Treat every interaction as professional correspondence. Programmes remember researchers who are precise and easy to work with, and that reputation compounds far beyond any single payout.

🔗 [Hackthebox cheatsheet](https://github.com/tarunjaswani/Hackthebox-cheatsheet)

🔗 [awesome cybersec](https://github.com/tarunjaswani/awesome-cybersec)

🔗 [GitHub profile](https://github.com/tarunjaswani)

> ### The technical finding is the part people practise and the part that gets discussed. It is not the part that decides outcomes. A vulnerability only matters once someone else can reproduce it, understand its impact, and fix it — and all three depend entirely on how clearly you wrote it down. Learn to find. Then learn to report, because that is the skill that turns a discovery into a fix.
>
> — **Tarun Jaswani**

🔗 [LinkedIn](https://www.linkedin.com/in/tarun-jaswani-a85b55401/)

### RELATED WRITING

Security research notes, vulnerability class references and testing methodology are published on GitHub, with developer-facing security writing on dev.to.

🔗 [dev.to profile](https://dev.to/tarun_jaswani_e9a4c1020df)

---

## References & Profiles

| Resource | Link |
|---|---|
| About.me | https://about.me/tarun_jaswani |
| Lessons Every Cybersecurity Engineer Learns From Real World Web Applications | https://dev.to/tarun_jaswani_e9a4c1020df/lessons-every-cybersecurity-engineer-learns-from-real-world-web-applications-4pn1 |
| Secure Coding Is More Than Fixing Vulnerabilities | https://dev.to/tarun_jaswani_e9a4c1020df/secure-coding-is-more-than-fixing-vulnerabilities-32jl |
| Vulnerabilities notes | https://github.com/tarunjaswani/Vulnerabilities-notes |
| Why Identity Is The New Security Perimeter | https://dev.to/tarun_jaswani_e9a4c1020df/why-identity-is-the-new-security-perimeter-29c6 |
| CORS Misconfiguration | https://github.com/tarunjaswani/CORS-Misconfiguration |
| CSV Injection | https://github.com/tarunjaswani/CSV-Injection |
| XSS | https://github.com/tarunjaswani/XSS |
| Hackthebox cheatsheet | https://github.com/tarunjaswani/Hackthebox-cheatsheet |
| awesome cybersec | https://github.com/tarunjaswani/awesome-cybersec |
| GitHub profile | https://github.com/tarunjaswani |
| LinkedIn | https://www.linkedin.com/in/tarun-jaswani-a85b55401/ |
| dev.to profile | https://dev.to/tarun_jaswani_e9a4c1020df |

---

**Tags:** `#Cybersecurity` · `#BugBounty` · `#VulnerabilityDisclosure` · `#TarunJaswani` · `#InfoSec` · `#SecurityResearch` · `#PenetrationTesting` · `#Ethics` · `#AppSec` · `#Career`

<sub>Written by Tarun Jaswani. Educational content — not professional advice.</sub>

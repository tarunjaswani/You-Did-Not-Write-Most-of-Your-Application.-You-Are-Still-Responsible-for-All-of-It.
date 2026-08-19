# You Did Not Write Most of Your Application. You Are Still Responsible for All of It.

> **APPLICATION SECURITY · SUPPLY CHAIN · DEPENDENCIES**

*A modern web app is a thin layer of your code sitting on hundreds of packages written by strangers, pulled automatically, updated silently, and audited by nobody. Every one of them runs with your application's permissions. This is the largest attack surface most teams have never assessed.*

---

**Security Researcher · Penetration Tester**  
Tarun Jaswani is an independent security researcher and penetration tester with over five years in offensive security, 100+ accepted vulnerability reports, and Hall of Fame recognition from Google, Zoho, TripAdvisor and Adafruit. He writes about security for the people who have to build and defend real systems.

---

## Contents

- [The Four Ways a Dependency Becomes an Attack.](#the-four-ways-a-dependency-becomes-an-attack)
- [What Actually Reduces This Risk.](#what-actually-reduces-this-risk)
- [The Question to Ask Before Adding Any Package.](#the-question-to-ask-before-adding-any-package)

---

**Run a dependency count on your last project. Whatever number you expected, it is higher.** A typical Node application with a handful of direct dependencies resolves to several hundred packages once transitive dependencies are pulled in. A Python project is smaller but the principle is identical. You reviewed the four libraries you chose. Nobody reviewed the three hundred that came with them, and every one of those executes inside your application with your application's permissions, your application's environment variables, and your application's network access.

🔗 [About.me](https://about.me/tarun_jaswani)

This is not an argument against using dependencies. Rewriting a date library from scratch is a worse security decision than importing a well-maintained one. It is an argument for knowing what you have actually installed, because the industry has spent a decade optimising for install speed and almost no time on install scrutiny.

🔗 [Secure Coding Starts Before The First Line Of Code](https://dev.to/tarun_jaswani_e9a4c1020df/secure-coding-starts-before-the-first-line-of-code-4gbl)

## The Four Ways a Dependency Becomes an Attack.

### TYPOSQUATTING

An attacker publishes a package with a name one keystroke away from a popular one. A developer typing quickly, or an AI assistant hallucinating a plausible package name, installs it. The package works exactly as expected — it usually wraps the real library — while its install script quietly reads environment variables and posts them somewhere. It is cheap to execute and it works because nobody reads the package name character by character.

### MAINTAINER COMPROMISE

A legitimate, widely used package has a maintainer whose account credentials are phished or reused from a breach. The attacker publishes a new version through the real account, and it propagates to everyone on a caret or tilde version range within hours. The package is genuine. The maintainer is genuine. The update is not.

### MAINTAINER HANDOVER

An unpaid maintainer burns out and hands the project to a volunteer who offered to help. That volunteer now has publish rights to a package running inside thousands of applications. Sometimes the offer is genuine. Sometimes it is a patient attack, and the malicious commit arrives months after the handover when nobody is watching any more.

### ABANDONED PACKAGES

No attacker required. A package stops being maintained, a vulnerability is disclosed against it, and no patch is ever published because nobody is home. Your application now carries a known, public, permanently unfixed flaw, and the only remedy is replacing the dependency entirely.

🔗 [Lessons Every Cybersecurity Engineer Learns From Real World Web Applications](https://dev.to/tarun_jaswani_e9a4c1020df/lessons-every-cybersecurity-engineer-learns-from-real-world-web-applications-4pn1)

> [!IMPORTANT]
> **The uncomfortable part**
>
> Install scripts run automatically with your user's permissions, at install time, before any code review has happened. On a developer laptop that means access to SSH keys and cloud credentials. In CI it means access to your deployment secrets.

## What Actually Reduces This Risk.

1. Commit your lockfile and mean it. A lockfile pins exact resolved versions including transitive ones. Without it, two builds a week apart can install different code. With it, every install is reproducible and every change is a reviewable diff.
2. Install with the lockfile-respecting command in CI. Use the flag that installs strictly from the lockfile and fails on mismatch rather than the one that silently resolves newer versions. This single change closes the gap between what you reviewed and what you deployed.
3. Run automated vulnerability scanning in the pipeline, not as a quarterly task. Build failure on a critical advisory is far cheaper than an incident. Accept that you will tune the noise for a few weeks; that tuning is the work.
4. Review dependency additions in code review the way you review code. A pull request adding three new packages deserves the question: what is this, who maintains it, when was it last updated, how many other packages did it pull in?
5. Disable install scripts where your toolchain allows it, and enable them selectively for the packages that genuinely need them. Most do not.
6. Prefer fewer, larger, well-maintained dependencies over many small ones. Each package is a separate trust relationship with a separate maintainer and a separate compromise path.
7. Generate and keep a software bill of materials. When the next widely-exploited advisory drops, the only question that matters is whether you are affected — and teams without an inventory spend days answering what should take minutes.

🔗 [Secure Coding Is More Than Fixing Vulnerabilities](https://dev.to/tarun_jaswani_e9a4c1020df/secure-coding-is-more-than-fixing-vulnerabilities-32jl)

🔗 [Vulnerabilities notes](https://github.com/tarunjaswani/Vulnerabilities-notes)

## The Question to Ask Before Adding Any Package.

- When was the last commit, and how many maintainers are active? A single-maintainer package with no activity in two years is a liability regardless of how well it works today.
- How many transitive dependencies does it bring? A package with sixty dependencies is sixty trust relationships, not one.
- Does it need install scripts, and what do they do? If a formatting library wants to run a post-install script, ask why.
- Could you write the part you actually use in fifty lines? Sometimes the honest answer is yes, and the dependency is not worth the surface it adds.

🔗 [awesome cybersec](https://github.com/tarunjaswani/awesome-cybersec)

🔗 [GitHub profile](https://github.com/tarunjaswani)

> ### You are responsible for code you did not write, cannot fully review, and did not consciously choose — because it arrived as a transitive dependency of something you did. The fix is not paranoia about open source. It is treating dependency selection as an engineering decision with a security dimension: pin what you install, scan what you pin, review what you add, and keep an inventory so that the next advisory takes minutes to answer instead of days.
>
> — **Tarun Jaswani**

🔗 [LinkedIn](https://www.linkedin.com/in/tarun-jaswani-a85b55401/)

### RELATED WRITING

More on secure development practice, threat modelling and application security is published on dev.to and in the security notes repositories.

🔗 [dev.to profile](https://dev.to/tarun_jaswani_e9a4c1020df)

---

## References & Profiles

| Resource | Link |
|---|---|
| About.me | https://about.me/tarun_jaswani |
| Secure Coding Starts Before The First Line Of Code | https://dev.to/tarun_jaswani_e9a4c1020df/secure-coding-starts-before-the-first-line-of-code-4gbl |
| Lessons Every Cybersecurity Engineer Learns From Real World Web Applications | https://dev.to/tarun_jaswani_e9a4c1020df/lessons-every-cybersecurity-engineer-learns-from-real-world-web-applications-4pn1 |
| Secure Coding Is More Than Fixing Vulnerabilities | https://dev.to/tarun_jaswani_e9a4c1020df/secure-coding-is-more-than-fixing-vulnerabilities-32jl |
| Vulnerabilities notes | https://github.com/tarunjaswani/Vulnerabilities-notes |
| awesome cybersec | https://github.com/tarunjaswani/awesome-cybersec |
| GitHub profile | https://github.com/tarunjaswani |
| LinkedIn | https://www.linkedin.com/in/tarun-jaswani-a85b55401/ |
| dev.to profile | https://dev.to/tarun_jaswani_e9a4c1020df |

---

**Tags:** `#Cybersecurity` · `#AppSec` · `#SupplyChain` · `#Dependencies` · `#npm` · `#DevSecOps` · `#TarunJaswani` · `#InfoSec` · `#OpenSource` · `#SecureCoding`

<sub>Written by Tarun Jaswani. Educational content — not professional advice.</sub>

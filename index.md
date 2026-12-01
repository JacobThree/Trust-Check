![TrustCheck logo](logo.svg){: width="80" style="display: block; margin: 0 auto;"}

**[Jump to the prototype ↓](#try-the-prototype)**

[The Problem](#the-problem) ·
[Who We Designed For](#who-we-designed-for) ·
[What We Learned](#what-we-learned) ·
[Existing Tools](#existing-tools) ·
[The Gap](#the-gap) ·
[Design Principles](#design-principles) ·
[Design Process](#design-process) ·
[Sketches](#sketches) ·
[Workflows](#workflows) ·
[Requirements](#requirements) ·
[Screenshots](#screenshots) ·
[Limitations](#limitations) ·
[How This Site Works](#how-this-site-works) ·
[All Screens](#all-screens) ·
[References](#references)

## The Problem

Many people receive suspicious text messages, emails, QR codes, and links every day.

However, they don't know how to tell whether or not the content is legitimate.

Most existing security tools show things such as certificates, domain names, URL structure, and threat scores. These signals are difficult for non-expert users to interpret.

This is an HCI problem as much as a cybersecurity problem: the hard part is not only detecting a threat, it is helping a person make a decision.

TrustCheck helps bridge this gap by translating technical language into plain language and producing actionable guidance.

## Who We Designed For

We mainly designed this for adults and older adults who may not feel confident with online security (Chen et al., 2025; Pehlivanoglu et al., 2024).

Secondary users include family members or caregivers helping someone less technical, and general users who only occasionally receive suspicious content.

**Users Need:**

- Plain-language explanations instead of technical terms.
- One clear recommendation about what to do next.
- Large text, strong contrast, big touch targets, and optional read-aloud.
- Simple navigation with one task per screen.
- Honest answers, including "we could not verify this."
- A way to verify things independently, such as the official app or website.
- Confidence that the content they check is handled privately.

**Frustrations:**

- Warnings that use jargon or are too long to read.
- Not knowing whether to click, reply, pay, or ignore.
- Feeling embarrassed or blamed for not knowing.

**Accessibility considerations:**

- Layouts must keep working when text size increases.
- Risk levels never rely on color alone; they use an icon, a text label, and color.

## What We Learned

Many people do not understand technical security language (Felt et al., 2015).

Long warnings are often ignored because they are hard to read (Felt et al., 2015).

People respond better to clear recommendations than complicated explanations (Felt et al., 2015).

QR codes can be risky because the actual destination may be hidden until the code is opened.

People often trust automated security tools more than they should (Parasuraman & Riley, 1997).

In a study of 182 adults aged 18 to 90, older age predicted a greater chance of falling for phishing emails, both in a lab test and in fake phishing emails sent to participants' own inboxes (Pehlivanoglu et al., 2024).

In a survey of 471 retirees, about 31% had lost money to online health scams, and those with limited digital protection skills were more likely to fall victim (Chen et al., 2025).

Scams can cause money losses that can't be undone, along with depression, anxiety, and shame (Shang et al., 2022).

## Existing Tools

Browser security warnings can detect suspicious websites, but they often do not explain the problem clearly.

Antivirus software can identify threats, but the messages are usually filled with technical language.

Email spam filters catch many phishing messages, but users still see suspicious content and may not understand how risky it is.

QR scanners open links quickly, but they usually do not explain the risk before the user opens the destination.

Security awareness resources teach general concepts, but they do not help people in the moment when they need quick advice.

## The Gap

**Traditional approach:**

- Detect suspicious content
- Show a warning
- Leave the final decision to the user

**TrustCheck approach:**

- Detect suspicious content
- Explain the warning signs in simple language
- Show why those signs matter
- Recommend the safest next step
- Teach users how to verify the information on their own

## Design Principles

**Recognition over recall:**

- Users are shown clear labels, examples, and options instead of having to remember cybersecurity terms.

**Progressive disclosure:**

- The most important information appears first, while more detailed information is available only when needed.

**Reduced cognitive load:**

- Information is kept short, simple, and easy to act on so users do not feel overwhelmed.

**Visual feedback:**

- When checking a suspicious link, QR code, or message, the interface shows what TrustCheck is analyzing and how confident it is.

**Action before education:**

- Users see what to do first, and read the longer explanation only if they want it (Felt et al., 2015).

**Calibrated trust:**

- TrustCheck never says content is "safe" (Parasuraman & Riley, 1997). It uses Lower Concern, Needs Caution, High Risk, and Unable to Verify.

## Design Process

We used a design process that included:

- Information architecture: a screen map, route map, user flows, and mock scenario data.
- Low-fidelity wireframes: every core workflow sketched without visual polish to test navigation and screen count.
- Design system and high-fidelity screens: typography, spacing, buttons, risk badges, finding cards, and icons, applied to 34 core screens plus 38 variations.
- Interactive Figma prototype: clickable workflows with simulated analysis, designed to test whether people understand each risk level and know what to do next.

## Sketches

Before building anything in Figma, we sketched our main screens on paper. These low-fidelity wireframes helped us work out the layout and flow before adding any polish.

[![Ten hand-drawn low-fidelity wireframes of TrustCheck: onboarding, home, choosing a check type, QR scanner, processing, safe and suspicious results, result details, settings, and history](screenshots/low-fi-sketches.png)](screenshots/low-fi-sketches.png)

## Workflows

We organized the main user flows around the tasks people want to complete.

This includes checking messages, links, QR codes, and screenshots:

```text
User sees something suspicious
↓
Open TrustCheck
↓
Choose content type
↓
Paste / scan / upload content
↓
Review what will be checked
↓
TrustCheck analyzes
↓
Result category
↓
Why TrustCheck is concerned
↓
Recommended next action
↓
Optional: verify, learn, save, or report
```

**Prototype paths:**

- Suspicious text message: Home -> Check Message -> Paste -> Review -> Checking -> High Risk -> Why? -> What should I do?
- Suspicious link: Home -> Check Link -> Review domain -> Checking -> Needs Caution -> Explain domain -> Verify official site
- QR scam: Home -> Scan QR -> Reveal hidden destination -> Analyze -> High Risk -> Explain -> Next step
- Screenshot: Home -> Screenshot -> Confirm -> Reading -> Result -> Highlight suspicious content
- Education: Learn -> QR Scams -> Example -> Back to Learn
- Accessibility: Settings -> Increase text size -> Return Home -> Verify layout still works

## Requirements

**Functional requirements:**

- Check a message: paste, type, or pick an example, and flag urgency, requests for money or passwords, gift cards, and suspicious links.
- Check a link: show the full address before analysis and explain misspellings, shortened links, and company mismatches.
- Scan a QR code: reveal the destination before the user opens it.
- Check a screenshot: preview the image, show a reading state, and highlight suspicious text.
- Show a result for every check with a risk level, the reasons, and a recommended next step.
- Keep a History of past checks that can be reopened.
- Provide short, example-based Learn cards on suspicious links, urgent payment requests, QR scams, fake logins, impersonation, and verifying a company.
- Provide Settings for text size, high contrast, reduced motion, and read-aloud, plus a Privacy and Trust explanation.

**Usability (HCI) requirements:**

- One primary task per screen.
- Start any check in two taps or fewer from Home.
- Show the result first and keep details behind a "Why?" action.
- Avoid jargon, use consistent words (link, warning sign, check, suspicious), and never shame the user.

**Accessibility requirements:**

- Touch targets of about 44 × 44 px or larger.
- Layouts that still work with larger text.
- Strong contrast, and risk states shown with an icon, a label, and color.
- Meaningful labels for screen readers, and reduced-motion support.

**Security and trust requirements:**

- Never display "100% safe" or fake precision such as a percentage chance of a scam.
- Never tell users to contact a sender using details from the suspicious message.
- Prefer independent verification, such as opening the official app or typing the website yourself.
- Always allow an "Unable to Verify" result and a clear error when analysis is unavailable.

**Scope:**

- A mobile-only prototype of about 390 × 844 px with at least 30 screens and four complete checking workflows.
- Analysis uses predefined scenarios and mock data, with no real detection backend.

## Screenshots

The prototype has 34 core screens, plus 38 more for error states, lessons, and variations so that every example shows its own result, warning signs, and advice. These are a selection, grouped by task, and every screen is shown in [All Screens](#all-screens) at the bottom of the page.

Screens use a calm light theme with a soft blue accent, rounded cards, and large readable text.

### Onboarding

Explains what TrustCheck can check, says plainly that it can be wrong, and lets people set up accessibility before they start.

![Step 2 of 4, What you can check: messages, links, QR codes, and screenshots, each with an icon and a short description](screenshots/s02-what-trustcheck-does.png){: width="220"}
![Step 3 of 4, TrustCheck helps, but it can be wrong: it points out warning signs and cannot promise anything is safe](screenshots/s03-trust-limits.png){: width="220"}
![Step 4 of 4, accessibility setup with text size options and switches for high contrast, reduce motion, and read results aloud](screenshots/s04-accessibility-setup.png){: width="220"}

*S02 What TrustCheck Does · S03 Trust & Limits · S04 Accessibility Setup*

### Home and Content Selection

A guided chooser for people who are not sure what kind of content they have. Each option uses everyday words and an example.

![What should I check? Four large cards: someone sent me words, I have a website address, I see a square code to scan, and I have a picture of it](screenshots/s06-what-should-i-check.png){: width="220"}

*S06 What should I check?*

### Results

The result leads with a labeled risk level and one clear action. The reasons come below, and each opens a plain-language explanation.

![High Risk result with the message 'This looks strongly suspicious', a What should I do button, and warning signs listed below](screenshots/s10-result-high-risk.png){: width="220"}

*S10 Message Result (High Risk)*

### Error States

When an image cannot be read, TrustCheck says so, gives tips for a clearer picture, and offers another way to continue.

![Error screen, We could not read this picture, with tips for a clearer picture and buttons to try a different picture or paste the message instead](screenshots/e-03-error-unreadable-picture.png){: width="220"}

*E-03 Unreadable Picture*

## Limitations

TrustCheck may sometimes produce false alarms or miss real threats.

Some users may trust the system too much and rely on it without thinking critically.

Privacy is an important concern, especially when checking links or messages. A real version should store as little as possible.

Some analysis is simulated using predefined scenarios, which means the results may not fully reflect real-world situations.

The prototype is not a replacement for a bank, the police, or an IT department.

## Try the Prototype

Here's our clickable prototype, made in Figma. Click through the screens below to try it out. All the results use made-up example data.

<iframe title="TrustCheck interactive prototype (Figma)" src="https://embed.figma.com/proto/MM9PuzobXKfiWwuxxPFsqN/TrustCheck-HCI?page-id=1%3A4&node-id=1-40&starting-point-node-id=1%3A40&embed-host=share&scaling=scale-down&content-scaling=fixed&hide-ui=1" width="100%" height="800" style="border:0" allowfullscreen loading="lazy"></iframe>

**Want to jump straight to one flow?** These open in Figma:
[Onboarding](https://www.figma.com/proto/MM9PuzobXKfiWwuxxPFsqN/TrustCheck-HCI?page-id=1%3A4&node-id=1-31&starting-point-node-id=1%3A31) ·
[Home](https://www.figma.com/proto/MM9PuzobXKfiWwuxxPFsqN/TrustCheck-HCI?page-id=1%3A4&node-id=1-40&starting-point-node-id=1%3A40) ·
[Check a message](https://www.figma.com/proto/MM9PuzobXKfiWwuxxPFsqN/TrustCheck-HCI?page-id=1%3A4&node-id=1-45&starting-point-node-id=1%3A45) ·
[Check a link](https://www.figma.com/proto/MM9PuzobXKfiWwuxxPFsqN/TrustCheck-HCI?page-id=1%3A4&node-id=1-58&starting-point-node-id=1%3A58) ·
[Scan a QR code](https://www.figma.com/proto/MM9PuzobXKfiWwuxxPFsqN/TrustCheck-HCI?page-id=1%3A4&node-id=1-71&starting-point-node-id=1%3A71) ·
[Check a screenshot](https://www.figma.com/proto/MM9PuzobXKfiWwuxxPFsqN/TrustCheck-HCI?page-id=1%3A4&node-id=1-82&starting-point-node-id=1%3A82) ·
[Error: empty message](https://www.figma.com/proto/MM9PuzobXKfiWwuxxPFsqN/TrustCheck-HCI?page-id=1%3A4&node-id=32-668&starting-point-node-id=32%3A668) ·
[Error: invalid link](https://www.figma.com/proto/MM9PuzobXKfiWwuxxPFsqN/TrustCheck-HCI?page-id=1%3A4&node-id=32-683&starting-point-node-id=32%3A683)

It can take a few seconds to load, so give it a moment.

## How This Site Works

This whole page is just one Markdown file (`index.md`) sitting in our GitHub repo, so we barely had to write any HTML. Whenever someone pushes a change to the `main` branch, GitHub Pages runs a tool called Jekyll that turns the Markdown into a normal website, and the update shows up about a minute later.

The design is Cayman, one of the free themes GitHub Pages supports. We picked it in a tiny settings file called `_config.yml`. The prototype above actually lives on Figma, and we embedded it here so you don't have to leave the page to try it.

## All Screens

Here's every screen from our Figma prototype in one image, with each row being one workflow. Click it to open the full size version so you can zoom in.

[![Every screen in the TrustCheck prototype, grouped into rows by workflow](screenshots/all-screens.png)](screenshots/all-screens.png)

## References

Chen, H., He, M., Xu, X., & Atkin, D. (2025). Examining older adults' vulnerability to online health scams: Insights from routine activity theory. *Frontiers in Public Health, 13*, 1585851. [https://doi.org/10.3389/fpubh.2025.1585851](https://doi.org/10.3389/fpubh.2025.1585851)

Felt, A. P., Ainslie, A., Reeder, R. W., Consolvo, S., Thyagaraja, S., Bettes, A., Harris, H., & Grimes, J. (2015). Improving SSL warnings: Comprehension and adherence. In *Proceedings of the 33rd Annual ACM Conference on Human Factors in Computing Systems (CHI '15)*. ACM. [https://doi.org/10.1145/2702123.2702442](https://doi.org/10.1145/2702123.2702442)

Parasuraman, R., & Riley, V. (1997). Humans and automation: Use, misuse, disuse, abuse. *Human Factors, 39*(2), 230–253. [https://doi.org/10.1518/001872097778543886](https://doi.org/10.1518/001872097778543886)

Pehlivanoglu, D., Shoenfelt, A., Hakim, Z., Heemskerk, A., Zhen, J., Mosqueda, M., Wilson, R. C., Huentelman, M., Grilli, M. D., Turner, G., Spreng, R. N., & Ebner, N. C. (2024). Phishing vulnerability compounded by older age, apolipoprotein E e4 genotype, and lower cognition. *PNAS Nexus, 3*(8), pgae296. [https://doi.org/10.1093/pnasnexus/pgae296](https://doi.org/10.1093/pnasnexus/pgae296)

Shang, Y., Wu, Z., Du, X., Jiang, Y., Ma, B., & Chi, M. (2022). The psychology of the internet fraud victimization of older adults: A systematic review. *Frontiers in Psychology, 13*, 912242. [https://doi.org/10.3389/fpsyg.2022.912242](https://doi.org/10.3389/fpsyg.2022.912242)

*Icons, including our shield logo, are from [Lucide](https://lucide.dev), a free open-source icon set.*

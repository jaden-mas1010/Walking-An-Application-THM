# Walking-An-Application-THM
Manual Web Application Security Review Using Browser Developer Tools
This repository documents my hands‑on analysis of a vulnerable web application from the Walking an Application room on TryHackMe.
The objective was to manually identify security issues using only built‑in browser tools—no automated scanners—mirroring real‑world reconnaissance and client‑side testing techniques.

📌 Overview
Modern browsers include powerful developer tools that allow deep inspection of how a web application behaves.
In this project, I used:

Page Source

Inspector (DOM Explorer)

Debugger / Sources

Network Panel

These tools enabled me to uncover hidden content, bypass UI restrictions, analyze JavaScript behavior, and inspect network requests.

🧭 1. Page Source Analysis
🔍 What I Investigated
Developer comments (<!-- -->)

Hidden links and internal pages

Framework version disclosure

External file references (CSS, JS, images)

🛑 Key Findings
A hidden link starting with “secr…” revealed restricted content.

Directory listing was misconfigured, exposing all files including flag.txt.

The application used an outdated framework, confirmed via a comment at the bottom of the source.

🧠 Skills Demonstrated
Manual enumeration

Identifying misconfigurations

Framework fingerprinting

🛠️ 2. Inspector – Paywall Bypass
🎯 Objective
Access a news article blocked by a “premium customer” overlay.

🧩 Method
Using the Inspector tool:

html
<div class="premium-customer-blocker" style="display: block;">
I modified:

Code
display: block;
to:

Code
display: none;
✔️ Result
The paywall disappeared, revealing the hidden article and a flag.

🧠 Skills Demonstrated
DOM manipulation

Understanding client‑side access controls

Bypassing UI‑level restrictions

🐞 3. Debugger – JavaScript Execution Analysis
🎯 Objective
Investigate a red popup that flashes and disappears instantly on the Contact page.

🧩 Method
Opened flash.min.js in the Debugger.

Used Pretty Print to reformat the minimized code.

Found the line:

javascript
flash['remove']();
Set a breakpoint on that line.

Refreshed the page.

✔️ Result
The popup remained visible, revealing another hidden flag.

🧠 Skills Demonstrated
JavaScript debugging

Breakpoint usage

Understanding obfuscated/minified code

🌐 4. Network Panel – AJAX Request Inspection
🎯 Objective
Analyze how the contact form submits data.

🧩 Method
Opened the Network tab.

Submitted the form.

Observed an AJAX request being sent.

Opened the response.

✔️ Result
The backend response contained another flag.

🧠 Skills Demonstrated
Network request inspection

Understanding AJAX behavior

Identifying backend responses

🧩 Flags Discovered
(Flag values intentionally omitted for security and THM policy)

Flag from temporary homepage comment

Flag from hidden “secr…” link

Flag from directory listing (flag.txt)

Flag from outdated framework update notice

Flag behind paywall (Inspector)

Flag from red popup (Debugger)

Flag from AJAX request (Network tab)

🧠 Key Takeaways
This project reinforced the importance of manual analysis in web security.
Using only browser tools, I was able to:

Reveal hidden content

Bypass superficial restrictions

Intercept background network traffic

Identify misconfigurations

Understand client‑side logic and vulnerabilities

These techniques are foundational for:

SOC Analysts

Web Application Penetration Testers

Bug Bounty Hunters


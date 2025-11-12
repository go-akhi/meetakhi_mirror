---
title: "Why My Gitea Embed Failed (and Why OAuth Was the Pivot)"
date: 2025-11-11
author: akhi
tags: [gitea, embedding, authentication, cookies, oauth, lessons-learned]
summary: "A breakdown of my attempt to embed Gitea seamlessly, why cookie injection failed, and how OAuth became the sustainable solution."
---

## 🌟 Introduction
On my journey to make an open-source affordable vercel-wordpress hybrid aimed at university students, I stumbled into a design choice. I wanted to show the users' code and give them complete control of their git repo, I wanted to embed the gitea instance in the user dashboard with scripted login so the user is logged in to gitea (which I use as the git server) as soon as they log into the app, improving the user experience.   

Having the user log in first into the app and then into gitea again might confuse the non-technical user. They might not even know that they are supposed to use the same login credentials.   

Having an embedded website with auto login would have been the almost-perfect solution till I got the custom UI in place, that's what agile is all about, after all. But, things don't always go my way and the automated login would not work, so I decided in favour of implementing OAuth2 and make the app even more secure. 

---

## 🎯 The Vision
- Describe the ideal flow: users log in once, see Gitea inside the dashboard, no friction.
- Connect to broader philosophy: autonomy, privacy, and seamless onboarding.

---

## 🛠️ The Experiments
- Cloudflare header overrides
- CSP / X-Frame-Options tweaks
- Cookie injection attempts (Flask helpers, domain alignment)
- Browser-side debugging
- Each with short notes, snippets, or diagrams.

---

## 🧱 The Mountain
- Why cookie injection failed: browsers enforce strict domain rules.
- Even with secure flags, you can’t set cookies for another domain.
- This is the same mechanism that makes Facebook’s tracking cookies possible — but only because their scripts legitimately load from `facebook.com`.

---

## 🔍 Cookies vs. Trust
- **Facebook analytics cookies**: survive because the browser contacts Facebook directly, attaching its cookies.
- **My Gitea cookies**: blocked because no cross-domain injection is allowed.
- **Lesson**: Gitea is designed to be trustworthy — no hidden analytics, no cookie smuggling.

---

## 🚪 The Pivot: OAuth
- Why OAuth was the natural solution.
- Instead of bending browser rules, embrace a standard protocol.
- Aligns with privacy-first design and sustainable architecture.
- Show a snippet of your OAuth setup or flow diagram.

---

## 🧠 Reflection
- Technical lesson: respect browser security boundaries.
- Philosophical lesson: trust-by-design systems resist hacks, and that’s a good thing.
- Personal takeaway: pivoting from workaround to principle is part of growth.

---

## 🚀 Key Takeaways
- Seamless embedding is harder than it looks.
- Browser security is the immovable mountain.
- OAuth is the sustainable path forward.
- Failure posts are as valuable as success stories.

---

## 💡 Closing Note
- Why sharing failures matters.
- How this shaped your next steps.
- Tease upcoming posts/projects.


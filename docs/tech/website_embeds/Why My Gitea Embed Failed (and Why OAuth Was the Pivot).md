---
title: "Why My Gitea Embed Failed (and Why OAuth Was the Pivot)"
date: 2025-11-11
author: akhi
tags: [Gitea, embedding, authentication, cookies, oauth, lessons-learned]
summary: "A breakdown of my attempt to embed Gitea seamlessly, why cookie injection failed, and how OAuth became the sustainable solution."
---

## 🌟 Introduction
On my journey to make an open-source affordable vercel-wordpress hybrid aimed at university students, I stumbled into a design choice. I wanted to show the users' code and give them complete control of their git repo, I wanted to embed the Gitea instance in the user dashboard with scripted login so the user is logged in to Gitea (which I use as the git server) as soon as they log into the app, improving the user experience.   

Having the user log in first into the app and then into Gitea again might confuse the non-technical user. They might not even know that they are supposed to use the same login credentials.   

Having an embedded website with auto login would have been the almost-perfect solution till I got the custom UI in place, that's what agile is all about, after all. But, things don't always go my way and the automated login would not work, so I decided in favour of implementing OAuth2 and make the app even more secure. 

---

## 🎯 The Vision
As I have described before, the vision was to have a seamless onboarding experience for the users. I have orchestrated the automatic user, team, and repo creation for users on my Gitea platform so users don't have to bring their own repo, that is, kind of, the whole vision for the app, but having the users sign up again on Gitea, or log in every time they open their Gitea repo, will introduce a lot of friction, not desirable. 

<p>But embed did not work out of the box, as we will see, and some of the workarounds did not align with my vision of the platform being open and transparent. </p>

---

## 🛠️ The Experiments
The first thing I saw when I tried to embed Gitea was that my browser did not allow embedded websites to load, at all. I looked into it and found that the page headers had an ```x-frame-options``` field set to ```SAMEORIGIN``` which meant loading pages outside of the domain was not allowed. And since I am serving Gitea using Cloudflare, I had the option to set up custom rules. So I went ahead and did just that. But that still did not work. 

Since the website I was serving, Gitea, was my own, I had full control over it and I went into the ```app.ini``` file to change the settings and under the ```[security]``` section, I set the desired options for allowing ```x-frame-options```.  The embed worked now but the user will again have to log into the embedded version. Again, not desirable. 

So I tried to log the user in automatically, using cookie injection. I would use a separate function to fetch the login page, put in the user's information and then take all cookies from that session and put them in the flask session for my app. This would have worked, if not for a very important security rule I never knew of. Browsers do not allow cookie injections from other websites, they enforce something called **Same Origin Policy** to not allow third pary cookies. If that rule was not in place, bad actors would be looking at every thing we do on the internet and before long, know all our passwords too. This was why when I inspected the developer console on my browser to look at all the cookies my website was saving on the user machine, there was no Gitea cookie over there, just the session cookie from my flask app. 

---

## 🧱 The (Un)breakable Wall  
This security feature of the browsers to not allow cross domain cookies did not allow me to set up automated login for my users. One workaround would be to host both the Gitea server and the app on the same domain, but that would hurt the branding, it might be OK for sign up but horrible for user retention because of the disconnect between the brand and the domain. Imagine a website that sells pancakes but has a domain name like ```buyonions.com```, the users would for sure believe the website has been hacked and changed, there will be no trust for the website among the users and returning customers, who have to put in the URL manually in their browsers, they will notice the difference, first time users who visit the website from a button or a link that does not show the actual address might not. 

And that made me wonder, how do tracking cookies from social media websites work, since they are essentially doing the same thing, loading and placing cookies from a different domain. It is just because the website is actually asking the browser to make the call to those websites to get those cookies. Those cookies survive because the web browser itself makes the request to the SNS servers and fetches the cookies. Since the browser enforces the ```SAMEORIGIN``` policy every time, when requests are made to the SNS servers, the browser attaches the cookies already saved on the device with the requests and the setup works. So when a website shows "n number of your friends also shared this.", that part of the website you're on, actually comes from the SNS servers and the browser directly asks for it by making a direct request. But in my case, I was trying to fetch the cookies and inject them into my app, which the browser discarded for they were from a different domain. 

---

## 🔍 Cookies vs. Trust
<p>The SNS cookies are sent out by the servers as cookies and I could not just fetch the website, take out the cookies and inject them into the flask app session since that is not what those cookies are meant for and neither how they were sent to the website. </p>  

---

## 🚪 The Pivot: OAuth  
The next step to implementing the vision was to set up my flask app as an OAuth provider which the Gitea server would trust and log the user in when they log in to the app and access the Gitea server. This also gives me the options to make authenticated API calls to display the user data in my web app using my own UI (which I will make, in time, the agile way), without using my admin token for everything. This also makes the app more secure and I do not have to stick to third party and tracking cookies which has always been a questionable practice from where I am looking. 

---

## 💡 Closing Note
Not being able to embed the entire gitea website into my app did set me back a little but I believe, it also made my app more secure and in line with standard practices, and taught me a lot about web development, something I had no idea about before starting on this project. 

The security rules that the browser enforces are put in place to protect the users and are made by some amazing and extremely knowledgeable people. Everyday, we stand on the shoulders of giants. They have already put in place a much more secure way of doing what I wanted to, even before I wanted to. 

With OAuth in place, user data is never exposed in plain text — not to me, not to third parties. That’s the kind of trust-by-design architecture I want my app to have.


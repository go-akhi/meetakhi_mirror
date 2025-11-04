I received an SMS from an unkown sender with a suspicious looking text and an even more suspicious URL. I know not to click on the URL because it rings a certain kind of bell inside my head. Here's what should ring a bell inside your head too:

### How to spot a malicious message
- **A sense of urgency**. 
    More often than not, if you look hard and long enough, you can spot the difference between a real message, be it an email, an SMS, a direct message on a social media site or even a phone call. Scammers want you to overlook their grammatical mistakes, slightly different URLs and other straight giveaways, and take wrong decisions. The best way to do so is to create a sense of urgency. On the other hand, legitimate communication from either your bank or your cloud service provider or even your SNS platform will never have that sense of urgency even when there is a deadline that you need to stick to. They will always convey their message in a calm tone so that you understand what is at stake and respond accordingly.

- **Typos in URLs**
    Most scam URLs look like a little typo in the URLs which otherwise would be reliable, well-known links. This is done in order to get those people to click who do not read their links properly before clicking, or in a state of urgency, could not spot the small mistakes in the links. The thing with links is that they are addresses for computers so while you might think ```banc``` is almost the same thing as ```bank```, a computer will never treat those two things as equal and if they are parts of a link, they will take you to two very different locations. 

- **Grammatical errors**
    More often than not, scam operations are based out of the country to escape law enforcement. The internet being so widespread has helped the scammers to have an offshore location. But with the safety the scammers think they have, they absolutely do not have the language abilities. In the age of AI, this has become less of a problem for the scammer as the LLMs are very good at almost every language. 


### Apply the tricks to an actual scam text

![*A scam text I received*](phishing1.png)

- The urgency of the message is right there, asking the receiver to take action within 6 hours.
- The URL looks like it might be ```whatsapp.com``` but is actually ```whiatsapp.com```.
- Even though there are no immediate grammatical errors, the language is not very formal. From a megacorp like Meta, the parent company of WhatsApp, you might expect a bit of legalese, as there are lawyers involved and this text has a very casual tone to it. 

This message is surely malicious, we have established that my WhatsApp account is not, in fact, in danger, but let's take a deeper dive and try to find out what the link was designed to do. However, before that, let's put some ground rules in place.


### What not to do with scam messages

- **NEVER CLICK ON A SUSPICIOUS LINK**
    Do not, EVER, click on a suspicious link. You might already know that it is a malicious link you are presented with and decide not to go ahead and follow any on-screen instructions but just the act of opening a link with a JavaScript enabled browser (every browser out there) can compromise your device, any accounts you're logged into and have your passwords leaked.

- Report if you can. 
    Contact your bank or other service providers if you receive such messages, other users who cannot tell apart a malicious message from a safe one might be at risk. The institutions can reach out to their users to alert them. 

With that in mind, let us dig deeper into this URL. 


### Forensic analysis

![whois](phishing2.png)

- We can see that this domain was registered very recently, 2025/10/20, not even a week ago, and is set to expire in a year. This domain was made to be a disposable scam attempt. 

- The updated timestamp is just 2 seconds after creation, suggesting an automated setup.

- While NameSilo is a legitimate registrar, it’s known for being used by scammers due to its low-cost, privacy-friendly registration.

- Unsigned DNSSEC. DNSSEC helps prevent DNS spoofing. Its absence isn’t proof of fraud, but combined with other factors, it adds to the risk profile.

![dig](phishing3.png)

- The IP address of this domain maps to ```103.19.190.221```, which falls under the Asia-Pacific IP range. 

![whoisip](phishing4.png)

- The hosting entity is Sun Network International Group Limited, located in Hong Kong. Which is not a major cloud platform, and thus attracts abuse because of low cost hosting.


#### Opening the link safely

[urlscan.io](urlscan.io) lets you inspect the URL in a safe sandboxed environment. For our link, urlscan.io provided very detailed information, a snippet of which is shared below:

![urlscan](phishing5.png)

It is clearly seen that the domain in question redirects twice in ```diversion.salesmartly.com``` based links before finally redirecting to actual WhatsApp servers in Tokyo. Next we will look through this intermediate service. 

Salesmartly is a known customer engagement platform—often used for chat widgets, lead capture, and marketing automation. This is what their manual has to say about diversion links: 

>On the [ Marketing-Diversion Link ] page, you can create a diversion link. After creation, you can promote the link. When visitors open the link, they can be diverted to different WhatsApp APP groups/communities/Telegram Bots (must first authorize WhatsApp API/WhatsApp APP//Telegram Bot).

So it is clear that opening this link will take you to a WhatsApp group or individual WhatsApp for Business account. Now let us actually open the link in a sandboxed environment and verify this. 

![website screen grab](phishing6.png)

---

This screen grab confirms that the purpose of the text message I received was to get me into a WhatsApp chat with this phone number registered in Indonesia. This can very well just be a marketing campaign at the very best (but n oone would actually go through all the pain of setting up a diversion link with salesmartly, buying a domain for typo squatting and setting up redirects to the earlier diversion links just to serve ads), or can be a way to plant ransomware on my phone or steal my credentials by sending and asking to execute code on my phone. And I am not in a mood to get pwned so I will stay away and report abuse to the registrar of this website. As should you, with any and all suspicious messages you get. 
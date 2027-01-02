## I build whole systems alone, and I'm still there when people start using them.

I'm Savaş Tutumlu, a software engineer in Istanbul. One of my systems scores a school's handwritten homework. Another I built and ran for a factory for fifteen months, and the factory now owns it. Four are apps in the App Store. Here is what was hard about them, and what I got wrong.

### A school's handwritten homework

Pupils photograph their paper homework. A rented vision model reads each answer against the teacher's key, my code checks what it says and does the sum, and the teacher can change any score. From 1 September to 22 December 2026: 260 pupils, 6,491 papers, 54,815 questions.

One day in September it refused a child's whole paper three times, because one question was blank. A check of mine wanted to know how many parts the answer had, and there was no answer. I took the check out the same afternoon. Now the model has to say "blank" in words, a missing part is read again, and an answer the model is unsure of goes on a list for the teacher.

How often is it right? On New Year's Day 2027 I ran it on 2,086 handwritten maths answers from China, Britain and the United States that people had already marked. The keys and the rules were public first, and the first run counts. On school pages from China it gave the same mark as the people on 94.1% of the answers, about as often as two people agree, and refused 3 of the 57 pages. On exams where half an answer earns part of the marks, it's behind people.

**[The test, with every mistake it made](https://github.com/savastutumlu95/homework-marking-test)** · [How a paper gets its score](case-studies/homework-reader.md)

### 241 companies, called before the exchange spoke

Most of my code is private, so here is something you can check without trusting me. On 28 September 2026 I published which companies would leave Borsa Istanbul's Islamic index and which would stay, and the Internet Archive kept a copy. The exchange published its own list about 38 hours later.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="case-studies/assets/index-241-dark.png">
  <img src="case-studies/assets/index-241-light.png" width="620" alt="241 small squares, one for each company. 31 are filled: I said they would leave, and they left. 3 are outlined: I said they would stay, and they left. The other 207 stayed, as I said.">
</picture>

That is 238 right. "Everyone stays" would have scored 207. It runs on written rules over the forms the companies file, with no machine learning. Two institutions have no form, and I set those by hand. One of my three misses still annoys me: the answer was on the company's form, my program had stored it, and my forecast never looked.

**[Run it yourself](https://github.com/savastutumlu95/index-forecast-241)** · [The three misses, and a bug that got past my checks](case-studies/index-forecast.md) · [My list, as archived](https://web.archive.org/web/20260928055246/https://www.saglama.com/cagri) · [The result](https://www.saglama.com/en/indices/changes/2026-10)

### The engine behind it, open

[saglama-engine](https://github.com/savastutumlu95/saglama-engine) is the code [Sağlama](https://www.saglama.com/en) measures listed companies with. Clone it and type `make`: it computes 16 real companies again from the lines in their own statements and compares them with what the site prints.

Where a statement leaves a doubt it gives a range. When it meets a debt line it can't place, it refuses the whole statement, because no figure is better than a wrong one. [How it learned that](https://github.com/savastutumlu95/saglama-engine/blob/main/docs/the-3.38-percent.md) is the page I'd read first.

### A factory, from the quote to the shipment

Sales, production, purchasing and stock in one system, in TypeScript on PostgreSQL, tied to the accounting they already had.

In July 2026 finished jobs kept coming back in the next day's plan. The planners had pressed "completed" and skipped the box count, and my code believed the count. It was repaired the same day. In September the code, the database and the hosting moved to the company's own accounts, and I removed my access.

[The plan that filled itself, and the handover](case-studies/factory-system.md)

### Prayer times, to the minute

[Mawla](https://www.mawla.app), my prayer app, ran a minute early at sunset. I added a minute, compared six cities and shipped it. Every day I had compared was in October. When I checked the year ahead, my fix was late on 254 of 387 days in Istanbul, so I threw it away and moved to the official tables.

The path a reminder takes is open: [mawla-reminders](https://github.com/savastutumlu95/mawla-reminders), the phone, the server and the database in TypeScript and SQL. `npm cit` tests it and plays a week for four phones. The page also tells about a repair that passed every test and would have changed nothing on a real phone.

[How a reminder finds its minute](case-studies/prayer-times.md) · [All four apps](https://apps.apple.com/us/developer/savas-tutumlu/id1875907690)

### Google Ads, in code

About $510,000 of ad budget since 2023. $430,000 of it went into one surgeon's account: 47,000 leads, at about $9 each. A lead is somebody who tapped through to the clinic's WhatsApp or sent its form. The code I use now sends a new campaign to Google as one request, lets Google check it before anything exists, and creates it switched off.

[How I run ads](https://savastutumlu.com/google-ads)

### Also mine

[Otocropper](https://okulyazilimevi.com/otocropper) (page in Turkish), a Mac app that cuts a scanned question book into single questions, with a small vision model I trained myself. On six exam booklets it had never seen, its new version handed over about 89 of 100 questions ready to use; the old one 24. [The public test, failures included](https://github.com/savastutumlu95/otocropper). A [3D island](https://savastutumlu.com/work/) you sail around in a browser, built on an open-source engine, where homework done right fills the tank. [SetupMotion](https://setupmotion.com), which turns a product manual into an assembly film.

### In somebody else's project

[complydoc](https://github.com/complydoc/complydoc) finds personal numbers in documents before an AI reads them. It had no rule for Turkish ID and tax numbers. I sent both on 28 December 2026, and [its author merged them the same day](https://github.com/complydoc/complydoc/pull/362).

On a Turkish invoice "V.D." is the tax office. In a Dutch name "v.d." is "van der". My first version took a Dutch phone number for a Turkish tax number. "I would've missed the Dutch phone number case entirely," wrote Duarte Cardoso, who made complydoc.

### In the AI age, the pilot matters

I decide what gets built, look at what comes out, and find out why it breaks. The check that refused the child's paper was careful code, and its tests passed. It took a child to show it was wrong. Answering for that is my job.

### Tell me what you want built

I'll tell you how I'd build it and where I think it breaks first. On a call I can open the homework reader for you, filled with invented pupils.

**savas@savastutumlu.com** · [CV](https://savastutumlu.com/cv/) · [Proof sheet](https://savastutumlu.com/proof/) · [LinkedIn](https://linkedin.com/in/savas-tutumlu)

I'm an economics graduate of UC Santa Cruz (B.A., 2018) who builds the software himself.

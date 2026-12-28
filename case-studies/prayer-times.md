# Mawla: the right minute

*Prayer times and the Quran, on the [App Store](https://apps.apple.com/us/app/id6758955958) and [Google Play](https://play.google.com/store/apps/details?id=com.mawla.app). No ads, on purpose.*

A prayer reminder has one job, and people plan their day around it. In Ramadan they break their fast by it. A minute early is a real mistake.

The code of this path is public: **[mawla-reminders](https://github.com/savastutumlu95/mawla-reminders)**. One command runs its tests and plays a week, minute by minute, for four phones.

## Two planners, one reminder

Phones lose their connection. iOS keeps at most 64 planned notifications for each app. Some Android phones kill an app and its alarms with it. So neither the phone nor the server can do this alone.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/prayer-dark.png">
  <img src="assets/prayer-light.png" width="620" alt="Seven days. Days 1 to 4: the phone reminds by itself, with 60 reminders planned when you opened the app. Days 5 to 7: you didn't open it again, so the server reminds.">
</picture>

- **The phone plans first.** On an iPhone with an account: four days, five prayers, up to three reminders each. That makes 60, under the limit of 64. Since version 1.10.0 (28 December 2026) an Android plans the same four days, if it may ring to the minute. If it may not, it plans nothing and the server does it all.
- **It tells the server how far its plan reaches.** Until then the server leaves this phone alone. If you have an account and stop opening the app, the server takes over by itself.
- **Every reminder is claimed before it is sent.** The claim is one row with a unique key: person, prayer, reminder, date. Only the run that wins the insert may send.
- **An old reminder is dropped.** The call to prayer expires 15 minutes after its minute.

## Claim first, then send

The order matters. If the server dies between the two, a reminder can be lost. The other order can send it twice. I chose the possible loss and made it smaller: a claim that never reached the push service is deleted, and the next run tries again.

## Every day I tested was in October

The public service I took the times from ran a minute early at sunset, compared with Diyanet, the authority most people in Türkiye follow. I added one minute, compared six cities on 18 October days, and sunset was exact on 100 of 108. On 14 October I shipped it.

Nine days later I checked it against the official tables for the year ahead. In Istanbul my fix was a minute or two late on 254 of 387 days. In all six cities it would have been late every single day of the coming Ramadan.

The error I had corrected changes with the season, and I had only looked at one season. I threw the fix away. Since 24 October Mawla uses Diyanet's own tables, in Türkiye matched to your district.

100 out of 108 had felt like proof. I had tested one season.

## A thousand rows, and no word about the rest

Until 24 September the newest accounts got no reminders from the server. The sender read everybody's settings in one request, and the database API returns at most 1,000 rows and says nothing about the rest. No error, no log line, just people missing. Now every list is read page by page.

## Green tests, and nothing would have changed

A phone without a network fell silent when its last plan ended, even if you opened the app every morning. In December I repaired that: the phone plans again from what it remembers. All tests were green. On a real phone it would have done nothing. The app first asks the sign-in library who you are, and without a network that library tries for 51 seconds before it says anything. My test phone was one I had written myself, and it answered at once.

Now the phone gives the server six seconds at most, and the real library runs in the test.

## Istanbul and Mecca share a clock

The app moved your city when the phone's clock changed to another zone. On the way to Mecca it doesn't change. At the end of December Istanbul's Fajr would have rung there 71 minutes late, and the fast begins with Fajr. Now the times follow the place, not the clock.

---

[The code](https://github.com/savastutumlu95/mawla-reminders) · [Mawla](https://www.mawla.app) · [Back to the profile](https://github.com/savastutumlu95)

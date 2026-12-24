# 241 forecasts, archived before the result

*Sağlama, my own product, reads the financial statements of 325 listed companies in Türkiye. In September 2026 I turned an index's own public rules into code and called its review in advance. The forecast and its result can be checked from outside.*

Twice a year Borsa Istanbul decides which companies may stay in its participation index, the one built on the rules of Islamic finance. Companies file a form with three ratios and four yes-or-no questions, and the rules are public. So I wrote the rules as code, ran my list of 241 members through them, and published my list before the exchange published its own.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/index-241-dark.png">
  <img src="assets/index-241-light.png" width="620" alt="241 small squares, one for each company. 31 are filled: I said they would leave, and they left. 3 are outlined: I said they would stay, and they left. The other 207 stayed, as I said.">
</picture>

That is 238 of 241. The honest baseline is high: "everyone stays" would have scored 207. So the number I look at is recall. I caught 31 of the 34 that left, and nobody I named stayed. (The exchange's notice lists 33 removals. The 34th had already left on 10 September.)

There is no machine learning in it. Three limits, a ten percent margin above each, and about 240 forms read exactly. The margin matters more than it looks: without it I would have accused eleven companies that stayed. Two institutions have an empty form, and I set them to "stays" by hand before the freeze, because the exchange already listed them that way. Without that it would have been 236.

It is one review. Replayed on the four before it, with only the forms filed by each deadline, the same rule is wrong on 28 of 954 names (40 without two short lists I made by hand) and "nothing changes" on 149. [All of it, name by name](https://github.com/savastutumlu95/index-forecast-241/blob/main/earlier-reviews/RESULTS.md). The next real one is April 2027, and [its rule is public already](https://github.com/savastutumlu95/index-forecast-241/blob/main/may-2027/PLAN.md).

[Run the forecast yourself](https://github.com/savastutumlu95/index-forecast-241): it downloads the archived list, works out every call again and compares it with what happened. The [engine](https://github.com/savastutumlu95/saglama-engine) that reads the statements is open too.

## How you can tell I didn't edit it afterwards

A date in my own private repository proves nothing to you. So the list was frozen on 28 September at 08:52 in Istanbul, in the [Internet Archive](https://web.archive.org/web/20260928055246/https://www.saglama.com/cagri) (in Turkish). [An earlier copy](https://web.archive.org/web/20260924044833/https://www.saglama.com/cagri), from the morning of 24 September, the last day for the forms, already names 29 of the 31. The [exchange's notice](https://www.kap.org.tr/en/Bildirim/1669816) came on 29 September at 23:00. After the freeze the code loads the saved file and never computes it again, and the scoring reads that same file.

## The three I got wrong

1. **An old list.** One company had left the index on 10 September. My member list was from July, so seven newer members had no call from me either. On the exchange's own list of that day, 247 names, the same rule is wrong on 5.
2. **An answer I had and didn't use.** One company had said "yes" to a question on its form. My form reader had stored that yes four days before the freeze. The forecast function read the three ratios and dropped the four questions. Of all the forms on my disk it was the only one with a yes.
3. **An event after the freeze.** One company asked a court for protection from its creditors a day later.

The third is a limit of the method. The first is carelessness. The second annoys me most: I had the answer and forgot to use it. The forecast has read all four questions since 30 September.

I first counted 239, found the old-list miss myself a day later, and published 238.

## The bug that got past my checks

In the main product a gate stands before every publication. It recomputes every published ratio from the stored reading, and stops the release if one number differs. I trusted it.

In October a review of other statements showed that eight companies print their bank loans in a row my reader didn't know. It had taken those rows as "not debt". For one company the site showed at most 7.18 % for interest-bearing debt. The right figure was 41.85 %, and the limit is 33.

The gate had let it through, because it recomputed from the same wrong reading. It could prove the arithmetic. It could not see a misread row.

The fix went live on 17 October, with eight public corrections. Since then a debt line the code recognises but can't place stops the whole statement. No forecast had depended on it. Before the release I ran the new reader over all the companies, and not only those eight. A second change I had packed in would have moved ten other figures that nobody had checked. I took it out.

## Why it prints ranges

When a statement doesn't settle a figure, Sağlama prints a range and says so. That costs me clean answers: many companies end as "undecided". I could guess and look better. But the people who read it would have no way to tell which figures were guesses.

---

Sağlama measures. It gives no ruling and no investment advice, and it has no tie to the exchange.

[The result, company by company](https://www.saglama.com/en/indices/changes/2026-10) · [The data, 241 rows](https://doi.org/10.5281/zenodo.23443305) · [Back to the profile](https://github.com/savastutumlu95)

# 1in46: a film that arrives minutes later

*You tell the app a dream, and it becomes a picture and a short film. On the [App Store](https://apps.apple.com/us/app/id6758945783) and [Google Play](https://play.google.com/store/apps/details?id=com.stutumlu.onein46).*

A phone request is over in seconds. A film takes minutes, it is made by somebody else's model, and it costs money every time. The person has usually put the phone away by then. The hard part is everything that can happen in between.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/film-dark.png">
  <img src="assets/film-light.png" width="620" alt="The provider calls: the film is saved, the voice is saved, the server dies. It calls again: film and voice are already there, the film is delivered, and only then the server answers received.">
</picture>

## How a film gets made

1. The app asks for a film. The server sets a credit aside, sends the job to the video provider with an address to call back, and answers without waiting for the film.
2. Minutes later the provider calls. It may call twice, or late.
3. The worker that answers takes the job for two minutes. If a second call arrives meanwhile, it is told to come back.
4. Every step that costs money is written down when it is done. If the worker dies and the call comes again, it goes on from the last saved step and doesn't buy the narration a second time. At worst the film comes without its narration.
5. If the film has to be tried a second time, the server writes that down **before** it orders it. Then a repeated call can see that a second film is already on its way.

## Saying "received" late, on purpose

The server says "received" only when everything is settled, and until then it answers with an error on purpose. That means more repeated calls. In return, a provider that calls again does the retrying for me, and a crash in the middle is an ordinary case.

## The refusal that came later

A video model can refuse a text. On 30 July 2026 I looked into films that had failed this way, and repaired it where I expected the refusal: in the answer to my own request. The text is softened and sent again.

Then I looked at the failed jobs once more. The provider had accepted them and refused them later, while the film was being made. The refusal had come through the callback, and my new code had never seen it. Now both places soften the text and try again.

## "Received", too early

In December an offline test showed that my callback answered "received" even when giving the credit back had failed. The provider was satisfied, nobody called again, and the credit would have stayed lost. I rebuilt the handler around one rule: nothing is acknowledged that isn't finished.

---

[1in46](https://1in46.com) · [All four apps](https://apps.apple.com/us/developer/savas-tutumlu/id1875907690) · [Back to the profile](https://github.com/savastutumlu95)

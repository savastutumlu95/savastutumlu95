# Dream Journal, Generative Media & Social Matching

A mobile journaling product that connects voice capture, reference-assisted interpretation, generated video, and optional social discovery.

**Problem.** Capturing a remembered dream should be quick. Interpretation and video generation can take longer than a mobile request, while social features need clear choices about when people reveal their identities.

**What I built.** An Expo and React Native application backed by Supabase, with audio transcription, journal records, retrieval from reference passages, asynchronous media jobs, similarity matching, and chat identity controls.

![Simplified architecture of the mobile capture, retrieval, media, and matching flows](assets/dream-journal-architecture.svg)

**Engineering decisions.**

- **Fit capture to the mobile lifecycle.** Recorded audio is transcribed through an HTTP upload. The client can prefetch a temporary transcription token while recording and refresh it when it is no longer fresh.
- **Carry preferences into retrieval.** The interpretation service retrieves reference passages using the user’s selected traditions and filters structured reference entries against those selections.
- **Track media as background work.** Video requests receive an accepted response and retain the provider request identifier for callback correlation. Callback handlers check terminal job states, and a scheduled database routine marks stale work as failed so it can be retried.
- **Make matching and disclosure explicit.** Vector candidates are reranked and checked against the retrieved candidate set before matches are stored. Identity reveal follows request, accept/decline, and cancel transitions; the database checks who can respond.

**Scope.** Interpretations are creative, reflective content. This case study describes inspected application logic and external service integrations. Source code and user content remain private; live reliability and model quality were not evaluated for this write-up.

**Stack:** TypeScript · Expo · React Native · Supabase · PostgreSQL/pgvector · Edge Functions · speech and generative-media APIs

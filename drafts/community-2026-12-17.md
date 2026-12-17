# Community drafts — 17 December 2026

Three drafts, ready to post as-is or edit first. None of these have been posted anywhere.
Posting is yours to do, whenever and if you want to.

Each one discloses plainly that you make Appray. None of them link directly to the App Store;
they link to the new blog post, which links to the App Store itself. That felt like the right
amount of self-promotion for a first post in each place.

---

## 1. Reddit — r/EntrepreneurRideAlong

**Why this subreddit:** it's built specifically for founders narrating real decisions and mistakes
from running their own business, self-promotion is allowed as long as the post is a genuine story
and not just a link drop, and the audience skews toward solo and early-stage founders who hit
exactly this kind of "is this worth my time" question constantly. It's a better fit than r/startups
or r/Entrepreneur, which lean more theoretical and are stricter about anything that reads as
marketing.

**Suggested title:** Three people told me the same thing in three different ways. I heard it as three separate, skippable requests.

**Body:**

> I run a one-person iOS app. Over about two months, three separate people emailed me asking for
> a "night mode" because the app was too bright to use before bed. Two from the UK, one from
> Germany, all strangers to each other.
>
> I read each one as a small cosmetic ask and did nothing, three separate times, because none of
> them sounded urgent on their own.
>
> What I didn't clock until much later: all three said "before bed." That's not a brightness
> complaint, that's a description of when and how people actually use the thing I built. I'd been
> treating one repeated signal as three unrelated coincidences, because it arrived in small
> pieces instead of one loud one.
>
> When I finally went looking, I found the app had been built with hardcoded colours from day
> one, so "add dark mode" wasn't a quick toggle, it was going through every screen and fixing an
> assumption I didn't know I'd made. Found a genuinely broken bit of UI in the process, a verdict
> label that went nearly invisible in dark mode, sitting there for months because nobody had ever
> seen it.
>
> Writing the full version of this up here: [link to blog post]
>
> Curious whether others have caught themselves doing this, treating a request as cosmetic or
> low-priority mainly because it showed up more than once instead of all at once. Where else does
> this pattern hide?
>
> (I'm Mariia, I build Appray, a no-AI app that gives indie builders a Build/Kill/Prove verdict on
> their own feature ideas. Not pitching it here, just the story.)

---

## 2. Quora

**Real question found, with existing answers already on it:**
"How do you decide which features to build first for a new software product?"
https://www.quora.com/How-do-you-decide-which-features-to-build-first-for-a-new-software-product

This is a genuine, already-active Quora question with a real search audience (people land on it
from search, not just from Quora's own feed), and the existing answers are mostly generic
prioritization-framework advice (RICE, MoSCoW, impact/effort grids). A specific, lived answer
should stand out.

**Draft answer:**

> I'll give you the test that actually survived contact with my own product, rather than another
> framework to sort your backlog into quadrants.
>
> Before you rank anything, ask of each candidate feature: can a real person be stuck or lose
> value *today*, on day one, without this specific thing? Not "would this be nice," not "did a
> competitor ship it," but would someone using the bare first version actually get stuck.
>
> Most feature ideas fail that test immediately, because most of them are for people who are
> already succeeding with your product. Export, themes, sharing, integrations: all genuinely
> useful, all solve a problem you only have once the core thing has already worked for someone
> once. None of that belongs in a first build.
>
> The second test, once something passes the first: could you do it by hand for your first fifty
> users instead of building it? If yes, do it by hand. It's slower per person and much faster
> overall, because you learn exactly where people get stuck instead of guessing and shipping the
> wrong automation.
>
> The one failure mode neither test catches: a feature that passes both and you still get wrong,
> because you answered confidently rather than correctly. I cut a "resume previous session" type
> feature early on, reasoned it through both tests, and the reasoning was fine, the conclusion
> was wrong, because I hadn't actually watched anyone use the thing yet. Testing with real people
> beats any test you can run in your head before you've built anything.
>
> I build an app (Appray) that walks founders through a structured version of exactly this
> question, eight rounds of questions ending in a Build, Kill or Prove verdict, mostly because I
> kept getting this wrong on my own project and wanted something less vibes-based than my own
> gut. Mentioning it only because it's the direct source of the method above, not as a pitch.

---

## 3. Indie Hackers (not Hacker News)

**Why Indie Hackers over Hacker News:** HN's Show HN and self-post culture is openly hostile to
anything that reads as app marketing, even framed as a lesson, and a one-person consumer iOS app
without a technical hook is a bad match for its front page. Indie Hackers is built around exactly
this kind of transparent, numbers-included build-in-public post, and the audience is other solo
founders who will recognise the situation rather than pile onto the "App Store review" of it.

**Suggested title:** I ignored the same feature request three times because it never arrived as one request

**Body:**

> Quick one from building Appray, my solo iOS app (no AI, no account, runs entirely on-device).
>
> Over two months I got three emails, from three strangers in two different countries, all
> asking for a "night mode" because the app was too bright before bed. I read each one as a small
> cosmetic nice-to-have and did nothing about any of them.
>
> What I missed for way too long: it was the same person, functionally, describing the same
> moment three times. "Before bed" wasn't incidental, it's when the app's actual job happens:
> you've had an idea, everyone else has gone quiet, and you're finally sitting with it alone. A
> full-brightness screen is a strange thing to hand someone at exactly that moment, and three
> unconnected people told me so, just never all at once and never loudly.
>
> When I went to fix it, the retrofit took three evenings, not because dark mode is inherently
> hard but because I'd built the whole UI with hardcoded colour values instead of semantic ones
> from day one. Found an actual bug doing it too: one of the verdict labels (the colour-coded
> Build/Kill/Prove pill) went almost unreadable in dark mode, sitting there the entire time
> because nobody, including me, had ever looked at the app with the lights off.
>
> Full write-up with the numbers: [link to blog post]
>
> Anyone else have a request that took them way longer to hear than it should have, specifically
> because it kept arriving in small, separate pieces instead of one obvious one?

---

### Before posting any of these

- Swap `[link to blog post]` for the actual published URL:
  https://appray.app/blog/does-my-app-need-dark-mode/
- Quora in particular rewards answering promptly after a question is active; this one already has
  answers, so there's no rush, but don't let it sit for months.
- None of these have been submitted anywhere. That's still on you to do, whenever you want to.

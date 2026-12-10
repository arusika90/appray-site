# Community drafts — 10 December 2026

Three ready-to-post drafts, built around today's blog post ("I decided Appray needed no
onboarding tutorial. One screen almost proved me wrong.",
https://appray.app/blog/why-appray-has-no-onboarding-tutorial/).
DRAFTS ONLY. Nothing here has been posted, submitted, or automated. Mariia posts these herself,
if and when she wants to, and should read each one and adjust to taste first (exact numbers,
tone, whether the link belongs at all) before using it.

---

## 1. Reddit — r/UserExperience

**Why this subreddit:** this post is a UX writing and testing decision (a confusing word on a
screen, caught by watching real users, fixed with copy instead of a walkthrough), which is
exactly what r/UserExperience is for rather than a general dev or founder audience. Checked
against every subreddit used in previous rounds: r/AppBusiness, r/AppDev,
r/AppStoreOptimization, r/ArtificialIntelligence, r/Entrepreneur, r/EntrepreneurRideAlong,
r/ExperiencedDevs, r/IndieDev, r/ProductManagement, r/ProjectManagement, r/SaaS, r/SideProject,
r/SoloDevelopment, r/UXDesign, r/UXResearch, r/buildinpublic, r/growthhacking,
r/iOSProgramming, r/indiehackers, r/iosdev, r/leanstartup, r/microsaas, r/mobiledev, r/privacy,
r/smallbusiness and r/startups have all been used, so r/UserExperience (confirmed real and
active, roughly 150-180K members, not used before) is the right fit and keeps this from
repeating one. Post as a text post, link at the end.

**Suggested title:** I skipped the onboarding tutorial. The thing that actually confused people
was one word on a results screen.

**Post body:**

I'm Mariia, I make a one-person iOS app called Appray. Before launch I read every onboarding
guide I could find, and they all landed on the same vague answer: it depends on your app. Mine
is eight rounds of questions and a verdict at the end, nothing gesture-based, nothing that
needed teaching, so I shipped with no tutorial at all. No slideshow, no tooltip, nothing.

I didn't just assume that was fine. Before launch I sat behind four people on TestFlight who'd
never seen the app and said nothing while they used it. Three opened it and started answering
the first question without reading any intro text, which is the normal outcome, people skip
intro screens almost every time.

The fourth person stalled, but not on the intro, she'd gotten past that fine. She stalled on the
verdict screen, which tells you to Build, Kill, or Prove a feature. She read "Prove" and said,
out loud, "prove it how." I had an answer in my head. It wasn't written anywhere on the screen.

I almost built a three-slide walkthrough explaining what the three verdicts mean. Didn't, because
I realised the actual problem wasn't a missing tutorial, it was a missing sentence under one
word. Took four support emails over six weeks (I should have fixed it after the first one, I
didn't, that's on me) before I added one line under "Prove" explaining what it means. Confusion
emails about it went to zero after that.

Curious whether other people building small apps have run into the same thing: a tutorial gets
reached for when the actual fix is one piece of copy that was never clear in the first place.
Longer writeup with the whole thing:
https://appray.app/blog/why-appray-has-no-onboarding-tutorial/

---

## 2. Quora

**On the question used:** a search confirmed a live, specific Quora question with a URL matching
its title: "How effective are full-screen tutorial overlays in mobile apps as a way of helping
users to understand the features and interface of an app?"
(https://www.quora.com/How-effective-are-full-screen-tutorial-overlays-in-mobile-apps-as-a-way-of-helping-users-to-understand-the-features-and-interface-of-an-app).
Quora blocks automated page fetches from here, so I could not open the page itself to check the
existing answers or whether it's still open to new ones, only confirm via search that the URL
and title are real. Check the page directly before posting, and hold this slot for a different
question if it turns out closed or already thick with answers saying the same thing.

**Answer (for "How effective are full-screen tutorial overlays in mobile apps as a way of
helping users to understand the features and interface of an app?"):**

Not very, in my experience, and I say that as someone who almost built one and then didn't.

I'm Mariia, I make a small iOS app called Appray. Before I shipped it I watched four people use
a test build cold, sitting behind them, saying nothing. Three of them opened the app, read the
first real question, and started answering it. They never looked at an intro screen because
there wasn't one, and I don't think they'd have read it if there had been. That matches what
I've seen written elsewhere about full-screen overlays specifically: people treat them as
something to get past, not something to read, so the information inside barely lands.

The one place my app genuinely confused someone wasn't the absence of an overlay. It was one
word on a results screen that needed a sentence of explanation and didn't have one. I nearly
"fixed" that by building a three-slide walkthrough. What actually fixed it was one line of copy
directly under the confusing word, which took twenty minutes and solved it completely, where the
walkthrough would have taken a week and solved nothing, since the confusing word still would have
shown up for everyone who skipped the slides, which is most people.

My rule now: before adding a tutorial overlay, go watch someone use the thing with no explanation
at all. If they stall on a specific word or button, that's a copy problem, fix the copy. A
full-screen overlay is almost always solving a problem that a different sentence, placed where
the confusion actually happens, would solve for free.

More on how I tested this and what changed:
https://appray.app/blog/why-appray-has-no-onboarding-tutorial/

---

## 3. Hacker News — Ask HN

**Why this format fits:** the last three rounds alternated Indie Hackers and Hacker News
(11-30 IH, 12-03 HN, 12-07 IH), so Hacker News is next to keep the two alternating rather than
repeating one twice running. This post's actual finding, that a tutorial often substitutes for a
missing sentence of copy, is the kind of specific, falsifiable claim Ask HN threads tend to
attract real disagreement on, more than a narrative blog-style post would.

**Suggested title:** Ask HN: Have you ever built (or almost built) an onboarding tutorial that
was really hiding a copy problem?

**Post body:**

Shipped a small iOS app with no onboarding tutorial, on purpose, after testing a build on four
people and watching three of them skip every intro screen without reading it, same as everyone
skips every "swipe to continue" screen ever shown to them.

The fourth person stalled on a results screen that used a word without explaining it. My first
instinct was to build a three-slide walkthrough explaining the app's terminology before the
questions even start. I didn't, because the stall wasn't really about missing onboarding, it was
about one word needing one more sentence next to it, which I added directly on the screen
instead. Took me four support emails and six weeks to get around to writing that sentence,
longer than it should have, but once it was there the confusion stopped completely.

Makes me suspicious of onboarding tutorials generally now, not as a category, but as a thing
reached for before anyone's checked whether the real problem is one unclear word or button that
a tutorial would just be working around instead of fixing. Anyone else caught themselves doing
this, building the walkthrough before checking whether a smaller, more specific fix would have
done the whole job?

Longer version with the actual numbers:
https://appray.app/blog/why-appray-has-no-onboarding-tutorial/

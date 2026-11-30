# Community drafts — 30 November 2026

Three ready-to-post drafts, built around today's blog post ("When should you actually ask
someone to rate your app?", https://appray.app/blog/when-to-ask-for-an-app-store-review/).
DRAFTS ONLY. Nothing here has been posted, submitted, or automated. Mariia posts these herself,
if and when she wants to, and should read each one and adjust to taste first (exact numbers,
tone, whether the link belongs at all) before using it.

---

## 1. Reddit — r/AppStoreOptimization

**Why this subreddit:** this post is specifically about where a native review prompt fires and
what that does to star ratings, which is an ASO and retention topic more than a general
founder or dev one. Checked against every subreddit used in previous rounds: r/AppBusiness,
r/ArtificialIntelligence, r/Entrepreneur, r/EntrepreneurRideAlong, r/ExperiencedDevs, r/IndieDev,
r/ProductManagement, r/ProjectManagement, r/SaaS, r/SideProject, r/SoloDevelopment, r/UXDesign,
r/UXResearch, r/buildinpublic, r/iOSProgramming, r/indiehackers, r/iosdev, r/leanstartup,
r/microsaas, r/mobiledev, r/privacy, r/smallbusiness and r/startups have all been used, so
r/AppStoreOptimization (confirmed as a real, currently active subreddit, not used before) is the
right fit and keeps this from repeating one. Post as a text post, link at the end.

**Suggested title:** My review prompt fired at the "moment of success" exactly like the guides
say. For a third of my users that moment was bad news.

**Post body:**

I make a one-person iOS app called Appray. It gives you a Build, Kill or Prove verdict on a
feature idea, so roughly a third of what it tells people, by design, is "don't build this."

I wired the system review prompt to fire the instant the first verdict rendered, because every
ASO guide says to ask right after a moment of success and that's the first moment anyone gets
anything out of the app. What I didn't think through: being told to kill an idea you've been
excited about for weeks is not a moment of success in the way that advice means it, even when
the verdict is correct and even when the person agrees with it an hour later. Six of the nine
one- and two-star reviews Appray has ever gotten landed in the six weeks after I shipped that
prompt. Two of the written reviews used some version of "discouraging." One said the app told
them their idea was bad and then immediately asked for five stars.

I moved the trigger to the second time someone opens the app, not the first, and only after a
non-Kill verdict. Three bad ratings since, against six in six weeks before. Not a controlled
experiment, I know, too many other things changed in the same period to call it proof. But the
specific complaint hasn't come back, in the star count or the text.

Curious if anyone else building something that occasionally has to tell a user "no" has run into
the same mismatch between the generic "ask after success" advice and what a win actually looks
like in your specific product. Longer version with the actual numbers:
https://appray.app/blog/when-to-ask-for-an-app-store-review/

---

## 2. Quora

**On the question used:** a direct search confirmed a live, specific Quora question with a URL
matching its title: "What are some tactics for preventing low ratings and negative reviews in
the iOS App Store?"
(https://www.quora.com/What-are-some-tactics-for-preventing-low-ratings-and-negative-reviews-in-the-iOS-App-Store).
Quora blocks automated page fetches from here, so I could not open the page itself to check the
existing answers or whether it's still open to new ones, only confirm via search that the URL
and title are real. Check the page directly before posting, and hold this slot for a different
question if it turns out to be closed or already thick with answers saying the same thing.

**Answer (for "What are some tactics for preventing low ratings and negative reviews in the iOS
App Store?"):**

One tactic that's specific to iOS and gets skipped in most lists: look hard at the exact moment
your app calls requestReview, not just whether you call it.

The standard advice, ask after a moment of success, never during onboarding, assumes every app's
best moment feels like a win to the person having it. That's not always true, and I found this
out the expensive way. I make a small app called Appray that gives people a Build, Kill or Prove
verdict on an idea, and about a third of its verdicts are "kill this." I'd set the review prompt
to fire the instant the first verdict appeared, since that's the first moment anyone gets value
from the app, by every definition except the one that matters here. Being told to drop an idea
you've been excited about is useful information. It is not a moment anyone feels like celebrating,
even when they agree with it later. Six of the nine bad ratings the app has ever received landed
in the six weeks right after I shipped that prompt, and two of the written reviews used some
version of the word "discouraging."

The fix wasn't removing the prompt, it was moving it off the moment that happened to be easiest
to code and onto one that actually signals a good experience for that specific app: the second
time someone opens it, and only after a verdict that wasn't bad news. If your app can hand
someone a result they didn't want, whether that's "declined," "not a match," or just "no," the
generic advice to ask after success needs a harder look at what success actually looks like for
the person on the other end of that specific screen, not just the next screen. I make Appray, a
no-AI decision tool for people deciding what to build, if the example is useful to see in full:
https://apps.apple.com/app/id6771850795

---

## 3. Indie Hackers

**Why this format fits:** the last two rounds alternated Hacker News and Indie Hackers (11-23
IH, 11-26 HN), so Indie Hackers is next to keep the two alternating rather than repeating the
same one twice running. IH's audience skews toward people actively running their own review
prompts and comparing conversion numbers, which fits this post better than HN's more technical
read of the same story. Posted as a milestone-style post in the main feed.

**Suggested title:** I found out the hard way that "ask after a win" isn't specific enough advice

**Post body:**

Quick one from four months of staring at App Store Connect's ratings-by-version screen, which is
the only thing close to analytics I let myself use, since Appray doesn't track anything inside
the app itself.

Appray gives solo founders a Build, Kill, or Prove verdict on a feature idea. About a third of
verdicts come back Kill. I shipped the native review prompt to fire the moment the first verdict
appeared, because that's the first point anyone gets anything from the app and every piece of
advice says ask right after value delivery. Six of the nine one- and two-star reviews Appray has
ever gotten arrived in the six weeks right after that shipped. The pattern in the text was blunt:
people felt ambushed for a rating request right after being told to kill something they cared
about, even when the verdict itself was fair.

Changed the trigger to the second app open, not the first, skipped entirely if the last verdict
was a Kill. Three bad ratings in the five months since, versus six in the original six weeks.
Won't call that proof, too much else changed in the same stretch, but the specific "ambushed"
complaint hasn't resurfaced since.

The generic lesson I'd pass on: "ask for a review after a win" is incomplete advice if your
product ever has to be the bearer of bad news. You have to define what a win looks like inside
your own product before that rule means anything, and I skipped that step the first time around.
Full writeup with the actual review text: https://appray.app/blog/when-to-ask-for-an-app-store-review/

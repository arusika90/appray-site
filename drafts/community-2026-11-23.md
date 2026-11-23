# Community drafts — 23 November 2026

Three ready-to-post drafts, built around today's blog post ("The bug report and the feature
request were the same sentence, and it took me two days to see it",
https://appray.app/blog/bug-report-was-the-feature-request/).
DRAFTS ONLY. Nothing here has been posted, submitted, or automated. Mariia posts these herself,
if and when she wants to, and should read each one and adjust to taste first (exact numbers,
tone, whether the link belongs at all) before using it.

---

## 1. Reddit — r/ExperiencedDevs

**Why this subreddit:** this post is fundamentally an engineering-triage question (a crash and
a feature request that turned out to be the same root cause), which fits a subreddit of working
developers better than a founder-community one this time. Checked against every subreddit used
in previous rounds: r/AppBusiness, r/ArtificialIntelligence, r/Entrepreneur,
r/EntrepreneurRideAlong, r/IndieDev, r/ProductManagement, r/ProjectManagement, r/SaaS,
r/SideProject, r/SoloDevelopment, r/UXResearch, r/buildinpublic, r/iOSProgramming,
r/indiehackers, r/iosdev, r/leanstartup, r/microsaas, r/mobiledev, r/privacy, r/smallbusiness
and r/startups have all been used, so r/ExperiencedDevs keeps this from repeating one. Post as
a text post, link at the end.

**Suggested title:** A crash spike and a months-old feature request turned out to be the same
bug, reported two different ways

**Post body:**

I make a one-person iOS app called Appray, so "the team" here is just me, but I think the shape
of this will be familiar to anyone who triages both bug reports and feature requests out of the
same inbox.

My crash count sits at one or two a week normally, from App Store Connect, bucketed by OS
version with no way to tie a crash to a person. One week it hit six, after a release that barely
touched anything. Separately, that same week, someone emailed asking (politely) for a feature
I'd heard some version of five times before since the spring and kept parking as "needs a proper
afternoon."

I spent two evenings chasing the crash and fixing it with what felt like a clean, narrow patch.
It wasn't until I reread my own feature-request note days later that I realised the crash and
the request were describing the exact same user action: someone starting a second piece of work
before finishing the first one. One group had tried it and the app broke loudly enough to email
me about it. The other group had asked, reasonably, to be allowed to do the thing on purpose.

My first instinct once I found the trigger was to just block the action and make the crash
number go back down, which would have worked and would also have permanently killed the
feature, since "we stopped you from doing that" and "we're building that" look identical from a
crash log. I caught it mostly by luck, rereading an email at the wrong (right) moment.

Curious how common this is for people who own both the bug queue and the feature backlog
yourselves: has a "fix" ever turned out to be the cheap version of a feature you'd been avoiding,
rather than an unrelated patch? Longer version with the actual numbers:
https://appray.app/blog/bug-report-was-the-feature-request/

---

## 2. Quora

**On the question used:** a direct search surfaced a live, specific Quora question with a URL
slug matching its title: "As a product manager, how do you prioritize bug fixes vs new product
features?" (https://www.quora.com/Product-Management/As-a-product-manager-how-do-you-prioritize-bug-fixes-vs-new-product-features).
Quora blocks automated page fetches from here, so I could not open the page itself to confirm
existing answers or whether it's still accepting new ones, only confirm via search that the URL
and title are real rather than a paraphrase. Check the page directly before posting, and hold
this slot for a different question if it turns out to be closed or heavily answered already.

**Answer (for "As a product manager, how do you prioritize bug fixes vs new product features?"):**

I'm not a product manager in the formal sense, I'm a solo founder who makes a small iOS app
called Appray and does my own bug triage and feature triage out of the same inbox, which turns
out to matter more than I expected.

The rule I used for a long time was simple: anything that breaks the app for someone beats
anything that would merely improve it for someone, full stop. That's still mostly right. What it
misses is a specific trap: sometimes a bug report and a feature request are not two competing
priorities at all, they're the same underlying problem described by two different people who hit
it at different points. One person tried something the app wasn't built to handle and it crashed.
Another person asked, politely, to be allowed to do that exact thing on purpose.

If you only look at severity and frequency, as most prioritization frameworks tell you to, you'll
"fix" the crash by blocking the action that caused it, which quietly kills the feature forever,
because from a bug tracker's point of view, "we prevented this" and "we built this" produce the
same clean graph: the bad behaviour stops showing up. Nothing in a ticket count tells you which
one actually happened.

What I'd add to the usual frameworks: before ranking a bug against a feature, check whether
they're describing the same user action from different sides. If they are, the question stops
being "which wins" and becomes "which version of fixing this actually respects what people are
trying to do." That's a different exercise than scoring severity against reach, and it's easy to
skip entirely if bugs and feature requests live in separate systems or get read by separate
people. I make Appray, a Build, Kill or Prove tool for exactly this kind of decision, if the
structure is useful to anyone: https://apps.apple.com/app/id6771850795

---

## 3. Indie Hackers

**Why this format fits:** the last round used Hacker News (Ask HN) for this slot, and the round
before that used Indie Hackers, so Indie Hackers is next to keep the two alternating rather than
repeating the same format twice running. IH's audience runs its own backlogs solo or near-solo,
which fits this post better than HN's broader, more purely technical crowd this time. Written as
a regular IH post rather than a reply, since I could not confirm a specific live thread to reply
to without guessing at a URL.

**Suggested title:** My bug fix and a feature request I'd been avoiding turned out to be the
same piece of unfinished work

**Body:**

Appray is a one-person iOS app, no analytics, no accounts, nothing that leaves the device. Which
means when something breaks, my only signal is a crash count from App Store Connect (bucketed by
OS version, no way to tie it to a person) and whatever people bother to email me about.

Normal week: one or two crashes. One week: six, after a release that barely touched anything.
Same week, an email repeated a feature request I'd heard five times since March and had kept
parking under "needs a proper afternoon" because the honest cost was higher than it looked.

I fixed the crash first, obviously, the way you're supposed to. Clean patch, narrow, done in an
evening once I found the trigger. It took me rereading my own request note days later, mostly out
of tiredness rather than diligence, to notice the crash and the request were the exact same
sentence: someone trying to start a second piece of work before finishing the first one. Some
people's attempt crashed loudly. Others had just asked, reasonably, to be allowed to do it.

The part that actually worried me: my first fix would have blocked the action entirely to make
the crash number drop, which also would have killed the feature for good, since "we stopped this"
and "we built this" look identical from a crash log's point of view. I caught it before shipping,
barely, and ended up doing the real data-model work I'd been avoiding instead of the cheap patch.

Posting this mostly because I suspect it's a pattern other one-person shops hit without noticing:
a "fix" that's actually the cheap, permanent version of a feature you've been deferring. Anyone
else caught themselves doing this? Full writeup with the actual numbers:
https://appray.app/blog/bug-report-was-the-feature-request/

# Community drafts — 3 December 2026

Three ready-to-post drafts, built around today's blog post ("Why Appray never asks you for
notification permission", https://appray.app/blog/why-appray-never-asks-for-notification-permission/).
DRAFTS ONLY. Nothing here has been posted, submitted, or automated. Mariia posts these herself,
if and when she wants to, and should read each one and adjust to taste first (exact numbers,
tone, whether the link belongs at all) before using it.

---

## 1. Reddit — r/AppDev

**Why this subreddit:** this post is about a concrete product and engineering decision, pulling
a notification feature because the permission prompt was about to cover for a data bug rather
than solve a real one, which is squarely an app-development topic rather than a marketing or
founder-strategy one. Checked against every subreddit used in previous rounds: r/AppBusiness,
r/AppStoreOptimization, r/ArtificialIntelligence, r/Entrepreneur, r/EntrepreneurRideAlong,
r/ExperiencedDevs, r/IndieDev, r/ProductManagement, r/ProjectManagement, r/SaaS, r/SideProject,
r/SoloDevelopment, r/UXDesign, r/UXResearch, r/buildinpublic, r/iOSProgramming, r/indiehackers,
r/iosdev, r/leanstartup, r/microsaas, r/mobiledev, r/privacy, r/smallbusiness and r/startups
have all been used, so r/AppDev (confirmed as a real, currently active subreddit, not used
before) is the right fit and keeps this from repeating one. Post as a text post, link at the end.

**Suggested title:** I was six days into building a notification feature before I noticed it
was covering for a bug, not fixing one

**Post body:**

I'm Mariia, I make a one-person iOS app called Appray. It runs an eight-round interview, and for
a while last spring, if you closed the app halfway through one, it would schedule a local notification:
"You've got an unfinished verdict." Tap it, land back where you stopped, carry on. No account,
no server, just UNUserNotificationCenter on your own phone.

I spent six days on it. Not on the notification call itself, which is maybe forty minutes of
code, but on the permission timing, what happens if you finish a different interview before the
reminder fires, the case where you've abandoned more than one, timezone handling for the delay,
a settings toggle to turn it off. All in service of a problem I hadn't actually looked at: why
the answers were gone in the first place.

They were gone because I'd never written the code to save an in-progress interview to disk.
Appray only persisted a finished verdict, since that's the thing people came back to read. Close
the app mid-interview and the eight rounds of answers vanished exactly as if they'd never
happened. I noticed this on day five, writing the bit that would restore your place when you
tapped the notification, and realizing there was no place to restore you to. A doorbell for a
house with no door.

Saving state as you go, round by round, took under two hours once I actually looked at it. Open
the app after closing it mid-interview now and you're back exactly where you left off. No
reminder needed, because there's nothing left to be reminded about. I deleted the notification
code the same afternoon rather than ship a permission prompt, to every single person who opens
the app, for a feature whose whole job was covering a hole I'd left myself.

Curious whether other people building something small have caught themselves doing this: solving
a UX problem around a bug instead of just fixing the bug, because the UX fix felt further along
and more fun to finish. Full writeup: https://appray.app/blog/why-appray-never-asks-for-notification-permission/

---

## 2. Quora

**On the question used:** a search confirmed a live, specific Quora question with a URL matching
its title: "Why do iOS apps sometimes save where you were when you return to it after going to
another app, but sometimes they reset like you closed the app?"
(https://www.quora.com/Why-do-iOS-apps-sometimes-save-where-you-were-when-you-return-to-it-after-going-to-another-app-but-sometimes-they-reset-like-you-closed-the-app).
Quora blocks automated page fetches from here, so I could not open the page itself to check the
existing answers or whether it's still open to new ones, only confirm via search that the URL
and title are real. Check the page directly before posting, and hold this slot for a different
question if it turns out closed or already thick with answers saying the same thing.

**Answer (for "Why do iOS apps sometimes save where you were when you return to it after going
to another app, but sometimes they reset like you closed the app?"):**

It's almost always a choice the developer made, or didn't get around to making, not something
iOS does to the app on its own.

iOS will keep an app in memory in the background for a while and just redraw the same screen
when you switch back, which looks like state was "saved" even though nothing was written to
disk. If the system needs the memory and kills the app in the background, or you force-quit it,
or you don't reopen it for long enough, that illusion breaks and you land back on whatever screen
the app actually persisted to storage, which might be the home screen if the developer never
wrote code to persist anything else.

I found this out building the wrong fix for it. I'm Mariia, I make a small app called Appray, an eight-round
interview that ends in a verdict. For a while it only saved the finished verdict to disk, never
the interview in progress, so closing the app partway through meant losing every answer you'd
given, the same jump back to the start you're describing, just triggered by closing the app
instead of the OS reclaiming memory. My first move was building a notification to tell people
to come back and finish. The actual fix, once I looked straight at it, was writing each answer
to disk as it's given, the same way the finished verdict already was, so there's a real place to
return to instead of a reset. Two hours of work, once I stopped treating the symptom.

If an app you use resets instead of resuming, it very likely means whoever built it only wired
up persistence for the "finished" state and not the "in progress" one, the exact gap I had.
Nothing about iOS forces that choice either way. More on what I found while fixing mine:
https://appray.app/blog/why-appray-never-asks-for-notification-permission/

---

## 3. Hacker News — Ask HN

**Why this format fits:** the last three rounds alternated Hacker News and Indie Hackers
(11-23 IH, 11-26 HN, 11-30 IH), so Hacker News is next to keep the two alternating rather than
repeating one twice running. The angle here, nearly spending a one-shot OS permission prompt on
papering over a bug instead of fixing it, is the kind of specific engineering postmortem HN's
Ask HN format rewards over a milestone post.

**Suggested title:** Ask HN: Have you ever built a whole feature to work around a bug, then
noticed partway through?

**Post body:**

I'm Mariia, I make a small iOS app called Appray. Spent six days building a local notification
for it: if you close it mid-task, get pinged a day later to come finish. Permission flow,
scheduling, a settings toggle, the lot.
Day five, writing the part that restores your place when you tap the notification, I realize
there's no "place" to restore, because I'd never written code to persist in-progress state in
the first place. I'd built a reminder to come back to a thing that, on reopening the app, would
still be empty.

The actual fix was writing state to disk as it's created, which took under two hours once I
looked straight at it instead of around it. I deleted the notification feature the same
afternoon. iOS gives you exactly one real shot at that permission prompt, a denial basically
can't be undone from inside the app, and I'd been about to spend it on a feature whose whole
reason to exist was a gap I'd left myself.

Has anyone else caught themselves building a workaround for a bug that turned out to be just as
much work, or less, than fixing the actual bug? Interested in what tipped you off, and how far
into it you usually get before you notice. Longer version of mine, with the actual numbers:
https://appray.app/blog/why-appray-never-asks-for-notification-permission/

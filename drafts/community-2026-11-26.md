# Community drafts — 26 November 2026

Three ready-to-post drafts, built around today's blog post ("What 'nothing leaves your device'
actually costs people", https://appray.app/blog/the-cost-of-no-account-no-sync/).
DRAFTS ONLY. Nothing here has been posted, submitted, or automated. Mariia posts these herself,
if and when she wants to, and should read each one and adjust to taste first (exact numbers,
tone, whether the link belongs at all) before using it.

---

## 1. Reddit — r/UXDesign

**Why this subreddit:** this post is about a line of product copy ("nothing leaves your device")
quietly encoding two different promises to two different audiences, which is a UX-writing and
product-decision story more than a dev or founder-economics one, so it fits a design-focused
subreddit better than the ones used so far. Checked against every subreddit used in previous
rounds: r/AppBusiness, r/ArtificialIntelligence, r/Entrepreneur, r/EntrepreneurRideAlong,
r/ExperiencedDevs, r/IndieDev, r/ProductManagement, r/ProjectManagement, r/SaaS, r/SideProject,
r/SoloDevelopment, r/UXResearch, r/buildinpublic, r/iOSProgramming, r/indiehackers, r/iosdev,
r/leanstartup, r/microsaas, r/mobiledev, r/privacy, r/smallbusiness and r/startups have all been
used, so r/UXDesign (distinct from r/UXResearch, already used) keeps this from repeating one.
Post as a text post, link at the end.

**Suggested title:** One sentence on our App Store page was doing two jobs, and I only noticed
when someone lost two months of work

**Post body:**

I make a one-person iOS app called Appray. Our App Store page says, in bold, "no account, no
sign in, nothing leaves your device." I wrote that line as a privacy claim. It turns out a chunk
of people were reading it as a durability claim, and I didn't notice the gap until the sixth
support email about it.

The pattern: someone runs the app for weeks, then cracks their phone screen, or just gets a new
phone and sets it up in a hurry, and loses everything the app had stored, because there was never
a server copy to restore from. That's not a bug. It's the literal thing the sentence says. But
the sentence reads completely differently depending on which job you hired it to do. If you came
to the app worried about a company holding your data, "nothing leaves your device" is reassuring.
If you'd never thought about that at all, the same five words just sound like a backup promise,
because that's the only frame you had for them.

Two promises, one sentence, and I'd been treating it as one thing because it was grammatically
one thing. My first couple of replies to the "I lost everything" emails were me explaining the
architecture, which answered a question nobody had asked and ignored the one they had, which was
closer to "can you get it back" than "why does your app work this way."

The fix wasn't rewriting the sentence, it was admitting the sentence was carrying weight it was
never built for, and adding an actual answer to the second job (an opt-in iCloud backup, off by
default, so the privacy claim stays intact for people who want it that way) instead of letting
one line of copy keep doing two jobs badly.

Anyone else have a line of UI copy or marketing copy that turned out to be answering a question
you didn't know you were being asked? Longer version with the actual emails:
https://appray.app/blog/the-cost-of-no-account-no-sync/

---

## 2. Quora

**On the question used:** a direct search surfaced a live, specific Quora question with a URL
slug matching its title: "What are the differences between cloud backup, cloud storage, and
cloud sync?"
(https://www.quora.com/What-are-the-differences-between-cloud-backup-cloud-storage-and-cloud-sync).
Quora blocks automated page fetches from here, so I could not open the page itself to confirm
existing answers or whether it's still accepting new ones, only confirm via search that the URL
and title are real rather than a paraphrase. Check the page directly before posting, and hold
this slot for a different question if it turns out to be closed or heavily answered already.

**Answer (for "What are the differences between cloud backup, cloud storage, and cloud sync?"):**

I'm not a cloud engineer, I'm a solo founder who makes a small iOS app called Appray, but I had
to learn this distinction properly a few weeks ago because getting it wrong in our App Store copy
caused actual confusion for real people, so I'll answer from that angle.

Cloud storage is just a place to put files that isn't your device. Cloud backup is a copy of data
that already exists somewhere else, kept so you can restore it if the original is lost or
damaged, you, in normal use, don't look at the backup copy directly. Cloud sync is different
again: it keeps two or more copies matching each other in near real time, which means if you
delete something on one device, sync will (usually, depending on the service) delete it
everywhere else too. That last part is the one people get bitten by: sync is not a backup,
because a sync will faithfully propagate a mistake.

The distinction mattered to me concretely: Appray stores everything locally on your device with
no account, which a lot of users correctly read as a strong privacy choice and a lot of other
users incorrectly read as "my data must be backed up somewhere, surely." It isn't backed up
anywhere, because there's no account and no server to back it up to, and a local-only app with no
sync has nothing protecting you from a lost or wiped phone. The fix we're shipping is closer to
backup than sync: an opt-in copy to the user's own iCloud account, not a live mirror, specifically
so a mistake on one device doesn't propagate and so the privacy claim (nobody but you can see it)
stays true. If you're evaluating an app's privacy or data claims, it's worth checking which of the
three it's actually offering, because "your data is safe" gets used loosely to mean all three.
I make Appray, a Build, Kill or Prove decision tool, if the actual example is useful to anyone:
https://apps.apple.com/app/id6771850795

---

## 3. Hacker News — Ask HN

**Why this format fits:** the previous two rounds alternated Indie Hackers and Hacker News
(11-19 HN, 11-23 IH), so Hacker News is next to keep the two alternating rather than repeating
the same format twice running. HN's audience will engage with the CloudKit/private-database
nuance (sync tied to the user's own iCloud account rather than a vendor's server) more precisely
than a general founder audience would. Written as a standalone Ask HN post rather than a reply,
since I could not confirm a specific live thread to reply to without guessing at a URL.

**Suggested title:** Ask HN: Has "no account, nothing leaves your device" ever backfired on your
users in a way you didn't expect?

**Body:**

I make a one-person iOS app (Appray, a Build/Kill/Prove decision tool, no analytics, no account,
everything local) and put "nothing leaves your device" on the store page as a privacy claim. Six
support emails in, I've learned it also reads as an implicit backup promise to anyone who's never
had reason to think about where their data lives, and there was never a server copy to give them
when they lost a phone.

The part I find interesting technically: the honest fix isn't "add a backend," it's CloudKit's
private database, which syncs to the user's own iCloud account and nowhere I can read, so it
doesn't actually break the privacy claim, it just needed the claim rewritten to be specific about
what "nothing leaves your device" does and doesn't cover. I'd been avoiding it for months on the
assumption that any sync feature muddies a clean story, which turned out to be lazier than it was
principled.

Curious whether others building local-first or privacy-first tools have hit the same mismatch
between the claim you meant and the claim people heard, and what you changed, copy or
architecture, once you noticed. Longer writeup:
https://appray.app/blog/the-cost-of-no-account-no-sync/

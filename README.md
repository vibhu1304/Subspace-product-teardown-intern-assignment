
## Why I Chose Subspace
I picked Subspace over Vocallabs for one reason: **the problem is closer to the user.**
Vocallabs is a B2B voice-AI platform — to evaluate it meaningfully, you need to be inside a sales or support workflow. Subspace, on the other hand, solves a problem every Indian college student and young professional faces daily: *subscriptions cost too much and nobody splits them properly.*
What drew me in further was the business itself. ₹36.5 Cr ARR, bootstrapped, profitable, zero external funding, and a 3-person team. That's not a startup burning VC money on growth hacks — that's a product that actually works. Which means the feedback that matters isn't "add more features." It's: **why isn't this 10x bigger already?** That's the question I tried to answer with these five feedbacks.

I went through the website (subspace.money), the Play Store listing, user reviews, the Subspace Admin app, and competitor research before writing a single word.
---
## The 5 Feedbacks
> Each feedback follows the structure: **(a) Observed → (b) Problem → (c) Ship instead**
---
### Feedback 1 — Trust Collapse After Subscription Sharing
**Pillars: UX · Features**
**Priority:  High**
**Framework: Porter's Five Forces (Threat of Substitutes)**

**(a) Observed**
On the Play Store (March 2026), multiple users reported the same pattern:
- *"I took an Amazon Prime subscription from an admin. He logged me out and Subspace didn't refund the amount, even now not responding to my texts and calls."*
- *"An admin removed me from a group because I requested an OTP twice. After I rated that experience 1 star, I started getting removed from other groups as well."*

There is no in-app dispute button, no buyer protection SLA displayed anywhere, and the only support contact on the Play Store listing is a Gmail address — not a support portal.

**(b) Problem**
Subspace's entire value proposition rests on strangers trusting each other with login credentials. When that trust breaks, there is no structured resolution — leaving the buyer out of money with no recourse. This isn't just a support issue; it's an existential trust problem for a marketplace business. Every unresolved complaint becomes a negative review that kills new-user conversion. The current admin-rating system is also easily gamed — admins can retaliate against 1-star reviewers, as the Play Store evidence shows.

**(c) Ship Instead**
Build an in-app **Dispute Flow**:
- A tappable *"Something went wrong"* button inside every active subscription card
- Freeze payout to the admin automatically until the dispute is resolved
- 48-hour claim window for the buyer; auto-refund to wallet if admin doesn't respond
- Remove admin ability to rate buyers — ratings should flow buyer → admin only, not the reverse
- Display a **"Protected Purchase"** badge on all subscription cards to signal safety upfront

**Tradeoff:** This slightly reduces admin trust in the short term, but the supply side will recover — and a trustworthy platform retains far more buyers long-term.

---

### Feedback 2 — Homepage Doesn't Explain What Subspace Actually Does
**Pillars: GTM & ICP · UX**
**Priority:  High**
**Framework: 7Ps (Promotion + Place)**

**(a) Observed**
The homepage (subspace.money) opens with a **location-picker modal before showing any product content**. The only headline visible is *"Your subscription management platform."* There is no hero explanation, no app screenshot, no concrete savings example, and no social proof beyond an ambiguous "India's No.1" claim. The three product pillars — Subscriptions, Rentals, Gift Cards — are never explained together. A first-time visitor cannot tell if this is a coupon app, a Netflix-sharing platform, or a fintech tool.

**(b) Problem**
Subspace is pioneering a genuinely new user behaviour: sharing subscriptions with strangers. That needs to be *explained*, not assumed. Forcing a location picker before communicating value is a textbook conversion killer. The ICP — price-conscious young Indians, students, Tier-2 city users — is exactly the audience most likely to bounce from an unexplained landing page. That's high CAC wasted on traffic that doesn't convert.

**(c) Ship Instead**
Redesign the above-the-fold section:
- Lead with one punchy line: *"Netflix for ₹50/month. Split it with 3 others on Subspace."*
- Show a 3-step visual: **Browse → Join Group → Login & Save**
- Move the location picker to after the user taps *"Get Started"*
- Add a *"Students save the most"* CTA to explicitly own the student ICP
- Include 3 real user testimonials with specific amounts saved (e.g. *"Saved ₹3,600 this year — Priya, Pune"*)

**Tradeoff:** A more opinionated homepage means narrowing the perceived audience, but Subspace's moat is in a specific ICP — trying to speak to everyone means speaking to no one.

---

### Feedback 3 — Admin Listings Disappear Without Explanation or Appeal
**Pillars: Features**
**Priority:  High**
**Framework: SWOT (Weakness → Opportunity)**

**(a) Observed**
A March 2026 Play Store review: *"I shared my JioHotstar subscription. After a few days, my subscription was suddenly hidden and no longer visible to users. I have been following up with customer service every day but there has been no proper response or resolution."*

There is no in-app notification to admins when their listing is hidden, no reason given, and no appeal mechanism visible from either the user app or the Subspace Admin app.

**(b) Problem**
Admins — the subscription sharers — are Subspace's **supply side**. They are effectively the product. Losing an admin due to unexplained listing removal destroys both the revenue Subspace earns from that listing and the long-term trust of the supply-side user. With a 3-person team, Subspace cannot afford to burn admins through poor communication. This is a classic marketplace supply-side neglect problem: most early marketplaces over-invest in buyer experience and let seller/admin experience decay — until supply dries up.

**(c) Ship Instead**
Add a **"Listing Health"** tab inside the Subspace Admin app (which already exists as a separate Play Store app):
- When a listing is hidden, push an in-app notification with: (1) the reason, (2) steps to resolve, (3) an ETA
- Add a listing-status badge — **Active / Under Review / Hidden** — always visible to the admin
- For policy-based removals, offer a one-tap appeal with a 72-hour resolution guarantee

**Tradeoff:** Adding appeal workflows increases ops load slightly, but the alternative — losing supply — is far more expensive.

---

### Feedback 4 — Genuine Moats Are Invisible to End Users
**Pillars: Competitor Analysis**
**Priority:  Medium**
**Framework: Porter's Five Forces (Competitive Rivalry + Threat of Substitutes)**

**(a) Observed**
On OnlyTech forums, an early Subspace adopter described it as *"similar to splitsub."* Tracxn lists 7 active competitors including myPaisaa, MoneyClub (TMC), and Finlok. On the Subspace website, app, and Play Store listing, there is **zero mention** of what makes Subspace different. The Negotiate API — which automatically negotiates subscription prices with brands — is one of the hardest-to-replicate features in Indian fintech. It is completely invisible to end users.

**(b) Problem**
Users who encounter a competitor have no reason to choose or return to Subspace. The Negotiate API is a genuine, structurally defensible moat — but it's being treated as a B2B talking point rather than a user-facing benefit. This is a positioning failure: the product has real differentiation that isn't showing up in acquisition or retention.

**(c) Ship Instead**
- Add a *"Why Subspace?"* section to the website with a direct callout: *"Only Subspace auto-negotiates your subscription price — no other app does this."*
- Inside the app, show a notification when the Negotiate API fires: *"Subspace saved you an extra ₹47 this month vs. list price."*
- Update the Play Store listing to include a specific "vs. competitors" bullet
- Add a landing page: `subspace.money/vs-splitsub` for search intent capture

**Tradeoff:** Calling out competitors by name carries reputational risk if they improve. Keep it benefit-first (*"only Subspace does X"*) rather than competitor-first (*"unlike splitsub"*).

---

### Feedback 5 — Student ICP Is Under-Activated Despite Being the Highest-LTV Segment
**Pillars: GTM & ICP · Potential Collaborations**
**Priority:  Medium**
**Framework: 7Ps (People + Promotion)**

**(a) Observed**
The Play Store listing mentions *"Extra deals for students who sign up with a college email"* — but the website has no student landing page, no campus ambassador program, and no college-specific deals on the homepage. The onboarding requires phone OTP; there is no WhatsApp-first flow despite WhatsApp being the primary communication tool for the 18–24 demographic. The *"Continue with WhatsApp"* option exists on the website but is placed **below** the phone-number input field — buried, not leading.

**(b) Problem**
Students (18–24, price-sensitive, heavy OTT consumers, WhatsApp-native, hostel-dwelling) are Subspace's highest-LTV ICP. They share subscriptions naturally, have strong in-college word-of-mouth networks, and their cost of acquisition through peer referrals is near-zero. Yet the GTM barely activates this segment. The student program exists inside the product but is absent from the growth motion. With ₹36.5 Cr ARR on zero external funding, even a 15% improvement in student retention compounds meaningfully.

**(c) Ship Instead**
- Launch a **Campus Ambassador Program**: 20 colleges, 1 ambassador each, referral code that unlocks ₹200 wallet credit for every 5 friends who join
- Move the WhatsApp login CTA **above** the phone-number field — reduces sign-up drop-off immediately with zero engineering cost
- **Collaboration opportunity**: Partner with Razorpay Rewardz or HDFC SmartHub Vyapar to bundle Subspace as part of a student financial toolkit
- Send a co-branded *"Subspace × [University] Student Pack"* email to incoming batches — low-cost, high-conversion

**Tradeoff:** Campus programs require consistent relationship management. Start with 5 colleges as a pilot before scaling — measure referral conversion before committing to 20.

---

## Prioritisation Summary

| # | Feedback | Pillar | Priority | Why Now |
|---|----------|--------|----------|---------|
| 1 | Dispute resolution flow | UX · Features |  High | Active churn, 1-star reviews, existential trust risk |
| 2 | Homepage clarity | GTM · UX |  High | Every rupee spent on acquisition is wasted without this |
| 3 | Admin listing transparency | Features |  High | Supply-side health = product health |
| 4 | Moat visibility | Competitor Analysis |  Medium | Competitive risk rising as category matures |
| 5 | Student ICP activation | GTM · Collaborations |  Medium | High-leverage growth unlock, low execution cost |

> Feedbacks 1–3 are high priority because they address active churn and broken trust — the two things that kill a marketplace fastest. Feedbacks 4–5 unlock growth, but only once the core experience is trustworthy enough to retain users post-acquisition.
---
## Frameworks Used
- **Porter's Five Forces** — competitive rivalry, threat of substitutes, and bargaining power analysis
- **7Ps of Marketing** — product, price, place, promotion, people gaps
- **SWOT** — supply-side weakness mapped to a concrete product opportunity
---

---
name: ugly-ads
description: Use when creating ugly ads — low-fi, native-feeling, pattern-interrupt ad concepts that don't look like ads. Covers static image copy (cartoon and realistic), text-based formats, and video/yapper briefs for Meta, TikTok, Instagram, Reddit. Always outputs AI image generation prompts ready for Nano Banana or any image gen tool.
---

# /ugly-ads

## Purpose

Generate ugly ad concepts and production-ready briefs. Ugly ads work because they bypass banner blindness, trigger authenticity bias, and mimic organic content. They are NOT simply low-effort — they are deliberately crafted to feel like real posts, real letters, real conversations.

**Core principle:** Polish is cheap. Raw is credibility. If your ad looks like an ad, it dies in the feed.

---

## Image Generation (Default Engine)

**Always render through fal.ai (`fal-ai/nano-banana-2`) by default, unless the user asks for a different tool** (Higgsfield, Nano Banana playground, prompt-only handoff, etc.).

Use the same FAL pipeline as the static-ads skill:
- Load `FAL_KEY` from the `.env` at the project root
- Text-to-image endpoint `fal-ai/nano-banana-2` (no reference image), or `/edit` when a reference image is supplied
- Queue API: POST to `https://queue.fal.run/fal-ai/nano-banana-2`, poll status, download the result
- Ugly-ad statics render vertical (4:5 or 9:16) or square (1:1) at 2K
- The reference script lives at `skills/references/generate_ads.mjs`; for a one-off concept a minimal single-prompt runner is fine

Every static concept still ends with a ready-to-paste AI image prompt so the user can run it anywhere if they choose to.

---

## What Makes an Ugly Ad Work (Psychology)

Seven biases at play every time a great ugly ad runs:

1. **Familiarity bias** — looks like content the viewer already consumes, so the brain relaxes
2. **Similarity bias** — stands out against the sea of polished brand ads; different = attention
3. **Authenticity bias** — feels like a real person thinking out loud, not a brand talking at them
4. **Cognitive fluency** — slightly uncomfortable or unexpected content forces the brain to slow down
5. **Contrast effect** — brain notices difference, not sameness; pattern interrupt is the mechanism
6. **Ingroup bias** — looks and sounds like someone from their world; trust transfers automatically
7. **Attention restoration** — people choose unpolished over polished when both are available

---

## The Ugly Ad Formula

Every ugly ad must contain all five elements:

| Element | What It Is | Example |
|---|---|---|
| **Keyword** | The word(s) the target audience is wired to notice — mirrors what they search, think, talk about | "ecom founders", "email revenue", "Shopify" |
| **Key Emotion** | The emotional trigger that moves them — not a fact, a feeling | "I struggle to...", "I was embarrassed", "I almost quit" |
| **Qualifier** | Language that pre-selects the right viewer and rejects the wrong one | "$100K+/month", "7-figure brands", "if you sell on Shopify" |
| **Outcome** | The specific result being promised — concrete, not vague | "added $80K in email revenue in 60 days" |
| **Native Format** | Presentation layer that matches the platform's organic UX | Reddit thread, screenshot, napkin sketch, DM thread |

---

## Three Visual Styles

Every static ugly ad concept is produced in **one of three visual styles**. Always specify which the user wants, or produce both and let them choose.

---

### STYLE A — CARTOON (Illustrated)

**What it is:** Flat 2D cartoon illustration with bold black outlines. Characters are anthropomorphized objects, exaggerated humans, or simple archetypes. Humor is the primary mechanism — the pain is real, the delivery is funny. The image does the emotional work so the headline doesn't have to.

**When to use:**
- The core pain is embarrassing or relatable and humor softens the self-recognition
- The audience skews millennial / B2C or founder with a sense of humor
- The product solves a problem that's hard to photograph (intangible services, behavior change)
- You want the ad to feel approachable and shareable

**Cartoon prompt style:**
> Flat 2D cartoon illustration, bold black outlines, warm muted color palette, comic book style. [Scene]. [Characters and expressions]. [Thought bubble or speech bubble text]. Simple background, no photorealism, 1:1 square format.

**Thought/speech bubbles:** Include the core insight or pain as a character's thought bubble — this is the line that makes the ICP feel seen. Keep it one sentence.

**Canva text layer:** Headline goes on top or bottom as a text overlay in Canva. The image should work as a stand-alone scroll-stopper even without reading the headline.

---

### STYLE B — REALISTIC (Photo / Lo-Fi)

**What it is:** Photorealistic AI-generated images or real photographs. Real environments, real objects — post-it notes, whiteboards, napkins, phone screens, printed reports, messy desks. The image looks like something from the ICP's actual life, photographed by them in a real moment of realization.

**When to use:**
- The ICP has a very specific daily environment you can mirror (desk, office, phone)
- The pain is a real physical moment (checking a dashboard, getting a notification, doing math on a napkin)
- You want maximum "that's literally me" identification
- B2B or sophisticated audiences where cartoon would feel too casual

**Realistic prompt style:**
> Photorealistic image, [lighting type]. [Scene and objects in detail]. [Any handwritten text on post-its, whiteboards, napkins — write exact text]. [Camera angle — slightly overhead, candid, natural]. No stock photo aesthetic, raw and unstaged feel. 1:1 square format.

**Key objects that perform in realistic style:**
- Yellow post-it note stuck on a laptop or monitor screen (handwritten message)
- Whiteboard with marker math — numbers the ICP recognizes from their own business
- Paper napkin with pen math — mid-meal founder realization
- Printed report with red marker circles and handwritten notes in the margins
- Phone on a bedside table showing a notification at 6am
- Coffee mug with ring stain next to a keyboard — late night context

**Canva text layer:** Short punchy headline added in Canva below or above the image. The image alone should convey the pain; the headline names it.

---

### STYLE C — EDITORIAL (Trade Announcement)

**What it is:** Mimics a trade publication announcement, industry newsletter, or LinkedIn article card. Clean layout — NOT polished brand creative. Logo top-left, date top-right, bold headline, subheadline with social proof number, and a two-photo split (authority figure left, proof environment right). Looks like content the ICP already reads in their industry. Zero ad recognition.

**When to use:**
- B2B or high-ticket service where credibility and authority need to be established fast
- Offer has a limited number of spots, clients, or seats — scarcity is real and specific
- ICP reads trade publications, attends industry events, or follows industry news
- The product has a strong social proof number (clients, transactions, outcomes) to anchor the subheadline
- You want the hook to trigger self-qualification: "Am I one of those [X]?"

**The three-part visual structure:**
1. **Header row** — Company logo (left) + date or issue number (right). Makes it look like editorial, not an ad.
2. **Text block** — Bold headline using the "We're Looking For [small specific number] [hyper-specific qualifier]" pattern. Subheadline with social proof: "See Why [N]+ [ICPs] [outcome verb] With [product]."
3. **Split image row** — Two photos side by side. Left: founder/authority figure (clean, confident, direct gaze — not a professional headshot, more like an event candid). Right: proof environment (conference booth, client meeting, team at work, award ceremony). Neither photo is polished. Together they say: "real person + real world traction."

**Headline pattern (non-negotiable):**
> "We're Looking For [6–12] [Hyper-Specific Qualifier] [Seeking/Ready For/Who Want] [Specific Outcome or Solution]"

- The number must be small and specific (6, 8, 10, 12 — never "a few" or "limited spots")
- The qualifier must sting slightly — the ICP reads it and thinks "that's describing me exactly"
- Never use vague qualifiers ("businesses", "entrepreneurs") — always use the specific identity ("7-figure DTC founders", "Healthcare enterprises needing HIPAA-compliant eCommerce")

**Subheadline pattern:**
> "See Why [N,000+] [ICP descriptor] [Result/Behavior] With [Product Name]"

**Image guidance:**
- Left photo: Authority figure. Real candid feel — event, office, outdoor. Not a professional headshot with plain background.
- Right photo: Proof world. Conference booth, client environment, industry event, product in use. Signals "this is real, this exists, other people are already in it."
- The two photos should NOT match in lighting or composition — deliberate mis-match reads as real, not staged.

**Editorial prompt style (for AI image gen — produce each photo separately):**
> Left: Candid photorealistic photo of [founder/authority figure description], [environment], natural lighting, slightly imperfect composition, not a headshot, real-world feel. Right: Photorealistic photo of [proof environment — conference, event, meeting, product in use], candid mid-action shot, real people, no stock aesthetic.

**Canva layout:** Build the full ad in Canva. Use the two AI images at the bottom. Logo + date as text in the header. Headline in heavy black or dark font, not brand font. Subheadline in smaller regular weight below. Keep the background white or off-white. No brand colors. No design flourishes.

---

## The 14 Ugly Ad Formats

These apply to all three visual styles. Choose format first, then style.

### 1. Big Font Text Ad
Large, bold typography over a plain background. One problem or provocation per frame. No brand colors.
**Best for:** Problem-aware audiences. Health, money, performance issues.
**Hook style:** Name the symptom directly. One line, maximum weight.

### 2. Letter / Gmail UX Ad
Mimics a handwritten letter, email thread, or Gmail inbox.
**Best for:** Service businesses, newsletters, B2B, founder stories.
**Hook style:** "We have to apologize." / "Not sure if you saw this."

### 3. Billboard Ad
Physical billboard aesthetic turned into a feed ad.
**Best for:** Bold positioning, contrarian takes, awareness.
**Hook style:** One short provocative statement.

### 4. Long Text Ad
Wall of copy. Slippery slope — each sentence pulls into the next. VSL in text format.
**Best for:** Lead gen, belief-shifting, info products.
**Hook style:** Start mid-story or with a statement that demands explanation.

### 5. Long Looping Video
60s–3min video where background footage is irrelevant. Text overlay carries the message.
**Best for:** Newsletters, education, intangible services.
**Hook style:** First frame text sets the problem. Background is wallpaper.

### 6. Ugly Visual / Problem Visual
Show the problem visually, not the solution. Visceral identification.
**Best for:** Any brand where the problem is visible or felt.
**Hook style:** Show the ugly first. Let them identify. Then name it.

### 7. Microsoft Paint / Retro Font Ad
MS Paint aesthetic, WordArt, Windows 95 style. Nostalgia effect for Millennials.
**Best for:** Consumer brands targeting 28–42 year olds. Test before scaling.
**Hook style:** Nostalgic framing around the problem.

### 8. Instagram UX / DM Screenshot Ad
Mimics Instagram stories, DMs, comments. Platform UX familiarity bias.
**Best for:** Any Meta campaign.
**Hook style:** DM conversation, comment reply, or story poll result.

### 9. Cartoonic / Illustrated Ad
Soft, approachable illustration. Works where realism would be too confrontational.
**Best for:** Mental health, kids, wellness, sensitive problem categories.
**Hook style:** Character in the problem state.

### 10. Reddit Thread Ad
Mimics a real subreddit post and comment chain.
**Best for:** Niche communities, B2B, tech, anything with a community.
**Hook style:** OP post asking the exact question the ICP asks on Reddit.

### 11. Whiteboard Ad
Handwritten problem/solution flow on a whiteboard. Messy, urgent, mid-thought.
**Best for:** Education, services, consulting, anything that explains.
**Hook style:** Problem written large. Arrow. Outcome.

### 12. Notes App / Post-It Notes Ad
iOS Notes, sticky notes, or phone notes. Mirrors private thinking.
**Best for:** Founder stories, process breakdowns, "I realized" moments.
**Hook style:** First note starts mid-realization.

### 13. Meme Ad
Before/after using recognizable meme formats. Language of the internet.
**Best for:** Retargeting, service businesses, B2B, brands without a physical product.
**Hook style:** Existing meme format matched to the emotional arc.

### 14. Open Seats / Scarcity Seat Ad
Trade-announcement layout. "We're Looking For [small specific number] [hyper-specific qualifier]." Looks like an industry publication post or LinkedIn article card, not an ad. Logo + date header, bold qualifying headline, social proof subheadline, split photo (authority figure + proof environment). Self-qualification mechanism: the ICP reads the number and asks "am I one of those [X]?"
**Best for:** High-ticket B2B, coaching, agency offers, SaaS with onboarding capacity, any offer where scarcity is real and the ICP has a strong identity.
**Hook style:** Specific number + hyper-specific qualifier. The smaller and more precise the number, the harder it hits. "6" outperforms "limited spots."
**Style:** Always Style C — Editorial. Does not work in Cartoon or Realistic styles.

### 15. Held Note (Window View)
A realistic photo of a hand holding a small piece of paper or notepad up against a window, with a real view behind it (street, rooftops, sky, parked car, daylight). The ad copy is handwritten on the paper in pen, with the ICP callout and the CTA highlighted in orange marker. It looks like a real person snapped a quick photo of their own notes, so it blends into the feed as organic content instead of reading as an ad. The whole message is short: an ICP callout, a hook, a two-sentence body, and a CTA. Nothing more.

**Distinct from Format #12 (Notes App / Post-It):** Post-it and Notes App mimic private digital or desk notes shot flat. Held Note is a hand physically holding paper against a bright window with a natural view behind the glass. The view and the daylight are what sell the "candid real moment" feel.

**Best for:** Any offer where authenticity beats polish. Agencies, coaches, founders, service businesses, B2B lead gen. Works anywhere the ICP scrolls past glossy ads all day and trusts what looks handmade.

**Hook style:** Highlighted ICP callout at the top names exactly who this is for, then the hook line right below it. Speak to one person. Keep it short.

> **CRITICAL — no structural labels on the paper.** The words `HOOK`, `BODY`, `CTA` (and any brackets) are internal brief structure ONLY. They must NEVER be written, drawn, or rendered on the paper. A real person does not label their own note. The handwritten paper contains only: the ICP callout, the hook line, the body sentences, and the CTA — the actual copy, nothing else. Any prompt that renders `[HOOK]`, `[BODY]`, or `[CTA]` on the image is wrong.

**Structure on the paper (top to bottom):**
These are the slots the copy fills, top to bottom. The slot names below are for your reference only and are NOT written on the paper.

| Slot (reference name only) | Function | Max length |
|---|---|---|
| ICP callout (highlighted header) | Names exactly who this is for | 1 line |
| Hook | One line that stops the scroll | 1 line |
| Body | The pain, then the turn | 2 short sentences |
| CTA (highlighted) | Single low-friction action | 1 line |

**Default CTA:** Always use **"Book a free call"** for this format unless the user specifies a different CTA.

**Production notes:**
- Setting: a hand holding plain white paper or a small notepad up to a window. Real view behind the glass (street, rooftops, sky, sunlight). The view and daylight are the authenticity signal.
- Handwriting: pen, slightly imperfect, real. Write ONLY the actual copy — no `HOOK`/`BODY`/`CTA` labels, no brackets, no template markers of any kind. Highlight the ICP callout and CTA in orange marker.
- Copy length: total message readable in 3-5 seconds. Two sentences of body, no more. If it needs a second read, cut it.
- No brand colors, no logo, no polish. The candid phone-photo feel is the entire mechanism.
- Placement: vertical (4:5 or 9:16) reads best in feed and Stories, but square works too.

**Output format for this style:** Use the Held Note Brief below instead of the Yapper Brief.

---

## Yapper / Video Ugly Ad Brief

For video ugly ads (highest ceiling format), the brief is loose — never a full script.

**Structure:**
1. **Overview** — Vibe and goal, not script.
2. **Recommended flow** — Hook → problem → story → product → outcome. Their own words.
3. **Must-get shots** — Non-negotiable visual moments.
4. **Visual notes** — Environment must make sense for the product. Where would someone naturally talk about this?
5. **Key talking points** — Value props as bullets. NOT a script.
6. **Hook options** — Script ONLY the hook (first 3–5 seconds). Rest: freestyle.

**First frame rules:**
- Phone held in hand, not on a tripod
- Environment matches product category
- No word-by-word captions — one headline max or none
- No background soundtrack, or barely audible
- No transitions
- If it looks produced, it's dead

---

## Held Note Brief (Format #15)

```
## [AD NAME] — Held Note (Window View) — Realistic — [Platform]

**Offer / ICP:**
[One sentence: who this is for and what they get.]

**Paper copy (handwritten, top to bottom — write ONLY the copy, never these slot names):**

ICP callout (highlighted orange header):
[Who this is for. e.g. "ecom founders doing $100K+/mo"]

Hook:
[One line that stops the scroll]

Body:
[Two short sentences max. The pain, then the turn.]

CTA (highlighted orange):
[Single low-friction action. e.g. "DM 'EMAIL'"]

**Scene / setting:**
[Describe the hand, the paper or notepad, the window, and the view behind the glass: street, rooftops, sky, parked car, daylight. Must read as a real candid phone photo.]

**AI Image Prompt (Nano Banana):**
[Full photorealistic prompt: a hand holding plain white paper (or a small notepad) up against a window with a real street/sky view behind it, warm natural sunlight. Write the exact handwritten pen text on the paper — only the actual copy (ICP callout, hook line, body sentences, CTA), with NO `HOOK`/`BODY`/`CTA` labels and no brackets anywhere. Highlight the ICP callout header and the CTA in orange marker. Slightly imperfect handwriting, candid unstaged feel, no stock aesthetic. Vertical 4:5 (or square 1:1) format. End the prompt with an explicit negative: "Do not write the words HOOK, BODY, or CTA, and do not draw any brackets or labels on the paper."]

**Canva text layer:**
[Usually none. The copy lives on the paper. If a headline is needed, one short line only.]
```

---

## Key Mistakes (What Kills Ugly Ads)

| Mistake | Why It Fails |
|---|---|
| Ugly for ugly's sake | No message = no result; format is a vehicle, not the product |
| Not thoughtful enough | Every word matters; lazy copy in an ugly wrapper is still lazy copy |
| Clever over clear | If it requires interpretation, it loses — always choose clarity |
| Apple Notes overuse | Saturated; brain now recognizes it as an ad |
| Stock or AI images used wrong | Generic scenes destroy authenticity bias instantly |
| Over-editing video | Transitions, word-by-word captions, soundtracks = "this is an ad" |
| Brand team approval | They turn ugly ads pretty; bypass or educate |
| High-AOV luxury brands | $10K+ B2C may need to stay polished to protect brand equity |

---

## Input Required

The user must provide (or Claude will ask for):

- **Brand / product / offer** — what is being advertised
- **Target audience** — who sees this; what they already believe
- **Core pain** — the specific problem addressed
- **Outcome / proof point** — concrete result, with numbers if possible
- **Platform** — Meta, TikTok, Reddit, Instagram
- **Style** — Cartoon, Realistic, or both
- **Format preference** — static, video, text-only, or "pick best"

---

## Process

1. **Load client context** — Read the client's `CLAUDE.md` for offer, audience, differentiators, proof points. If none, ask.
2. **Identify core pain** — The single moment that makes someone stop scrolling. Not a category — a specific symptom or situation.
3. **Select style** — Cartoon, Realistic, or Editorial (or one of each). Match to the ICP's world and the pain's nature. Format #14 always uses Style C.
4. **Select format** — Choose from the 14 formats. Match to platform and pain type.
5. **Apply the formula** — Keyword + Key Emotion + Qualifier + Outcome + Native Format. All five present.
6. **Write the concept** — Scene, objects, text, emotional logic. Specific enough to generate with zero extra context.
7. **Write the AI image prompt** — Style-appropriate prompt ready to paste into Nano Banana or any image gen tool.
8. **Write the Canva text layer** — Headline that goes on top of the image. Short, punchy, names the pain.
9. **3-5 Second Audit** — Before finalizing any copy in the ad (whiteboard text, sticky note, headline, video hook), read it cold and time yourself. If the ICP can't absorb the full message in 3-5 seconds, it's too complex. Apply the three-line test: each line = one idea, third line = the turn. No math to decode, no relationships between numbers to figure out. If it requires interpretation, rewrite it. Then flag any remaining mistakes from the mistakes list.

---

## Output Format

For each static concept:

```
## [AD NAME] — [Style: Cartoon / Realistic] — [Format Type]

**Concept:**
[The scene, the emotional logic, why this hits. 2–3 sentences.]

**Objects / Elements:**
[Everything in the frame — post-its, whiteboards, characters, thought bubbles, screen text. Exact copy for any handwritten or on-screen text.]

**Canva Headline (add as text layer):**
[Short punchy line to overlay in Canva. This is what names the pain.]

**AI Image Prompt (Nano Banana):**
[Full prompt, ready to paste. Includes style, scene, objects, any text in the image, lighting, angle, format.]
```

For video/yapper concepts, use the Yapper Brief structure instead.

---

## Proven Concept Bank

### Cartoon Concepts (Example: Email Retention Agency)

These are validated directions. Adapt characters and copy for other clients.

---

**THE WAITING ROOM** — Cartoon — Notes App / Problem Visual

**Concept:** Anthropomorphized subscriber who signed up to the email list in 2022 is sitting in a waiting room. He has an enormous beard from waiting so long, cobwebs on his shoulders, holding a ticket that says #47,001. The sign reads "NOW SERVING: —". Clock has no hands. Humor + guilt in one image.

**Objects / Elements:**
- Cartoon man with giant beard, cobwebs on shoulders
- Paper ticket: "#47,001"
- Wall sign: "NOW SERVING: —"
- Broken clock (no hands)
- Thought bubble: *"Signed up in 2022. Still waiting for their first email. But they paid Meta $30K last month for more people like me."*

**Canva Headline:**
> Your email list has been waiting 847 days for you to say something.

**AI Image Prompt (Nano Banana):**
```
Flat 2D cartoon illustration, bold black outlines, warm muted color palette, comic 
book style. A tired cartoon man with an enormous long beard sitting in a plastic 
waiting room chair. He has cobwebs on his shoulders and clothes. He holds a paper 
ticket reading "#47,001". On the wall a sign reads "NOW SERVING: —" with nothing 
after the dash. A wall clock has no hands. The room is empty and dusty. The man 
looks resigned and slightly bitter. Thought bubble: "Signed up in 2022. Still 
waiting for their first email. But they paid Meta $30K last month for more people 
like me." Simple background, no photorealism, 1:1 square format.
```

---

**THE RESTAURANT** — Cartoon — Problem Visual

**Concept:** Ecom founder (frazzled, apron, sweat drops) is a waiter serving plate after plate of food — each plate has a dollar sign — to a single enormous fat customer wearing a bib that says "META". Outside the window, 20 past customers are pressed against the glass, ignored, holding signs. The founder doesn't notice.

**Objects / Elements:**
- Frazzled founder waiter with apron and sweat drops
- Fat cartoon customer, blue bib labeled "META", knife and fork raised, huge grin
- Plates with dollar sign symbols on them
- Crowd of 15–20 cartoon customers outside the window holding signs: *"We already bought from you"* / *"We want to give you more money"*
- Founder thought bubble: *"If I serve him enough, maybe this month will be profitable."*

**Canva Headline:**
> Your best customers are outside watching you feed Meta.

**AI Image Prompt (Nano Banana):**
```
Flat 2D cartoon illustration, bold black outlines, warm muted color palette, comic 
style. A cartoon restaurant scene. A frazzled ecom founder wearing an apron and 
sweating profusely carries multiple plates with dollar sign symbols toward a single 
enormously fat customer at a restaurant table. The fat customer wears a blue bib 
labeled "META", has a huge grin, holds a knife and fork in the air. Outside the 
restaurant window a crowd of 15-20 cartoon customers are pressed against the glass 
looking hungry and ignored, some holding signs reading "We already bought from you" 
and "We want to give you more money". Founder thought bubble: "If I serve him 
enough, maybe this month will be profitable." No photorealism, 1:1 square format.
```

---

**THE PLUMBER** — Cartoon — Problem Visual

**Concept:** Ecom founder frantically pours water with $ signs from a Meta-branded hose into a bucket. The bucket has enormous holes labeled "no welcome email", "no post-purchase flow", "no winback", "no segments". Money splashes everywhere. Two feet away, a cheerful plumber holding a patch kit labeled "email flows" waves desperately — completely ignored.

**Objects / Elements:**
- Stressed founder pouring from hose labeled "META ADS"
- Water with floating $ signs
- Bucket with 4 large labeled holes
- Money/water splashing on floor
- Small cheerful plumber with patch kit labeled "email flows"
- Plumber thought bubble: *"Sir. SIR."*

**Canva Headline:**
> You're not bad at acquiring customers. You're bad at keeping them.

**AI Image Prompt (Nano Banana):**
```
Flat 2D cartoon illustration, bold black outlines, warm muted color palette, comic 
style. A stressed cartoon ecom founder pours water from a large hose labeled "META 
ADS" into a bucket. The water has dollar sign symbols floating in it. The bucket 
has 4 large holes labeled: "no welcome email", "no post-purchase flow", "no winback", 
"no segments". Water and dollar signs splash all over the floor. Two feet away, a 
small cheerful cartoon plumber holds a patch kit labeled "email flows" and frantically 
waves his arms trying to get the founder's attention. Nobody notices the plumber. 
Plumber speech bubble: "Sir. SIR." Simple white background, no photorealism, 
1:1 square format.
```

---

**THE GRIM REAPER** — Cartoon — Billboard / Problem Visual

**Concept:** Night before Black Friday. A Grim Reaper wearing a Facebook-blue hooded robe with the Meta logo on it knocks politely on a cute ecom store door. He holds a clipboard: "Account Review. Est. resolution: 5-10 business days." Inside, the founder peers through the peephole with wide terrified eyes. Calendar shows November 26. A sign on the store wall: "88% of revenue dependent on Meta."

**Objects / Elements:**
- Meta-blue Grim Reaper with Meta logo on robe
- Clipboard: *"Account Review. Est. resolution: 5-10 business days."*
- Ecom founder's terrified eyes visible through peephole
- Wall calendar: "November 26"
- Sign on store exterior: *"88% of revenue dependent on Meta"*
- Founder thought bubble: *"Not now. Not today. Please."*

**Canva Headline:**
> He doesn't come every year. But when he does, it's always your biggest week.

**AI Image Prompt (Nano Banana):**
```
Flat 2D cartoon illustration, bold black outlines, muted warm color palette, comic 
style. Nighttime. A cartoon Grim Reaper wearing a Facebook-blue hooded robe with 
the Meta logo on it stands outside a small cheerful ecom store, knocking politely 
on the door. He holds a clipboard reading "Account Review. Est. resolution: 5-10 
business days." Inside the store, a cartoon founder is visible peering through the 
door peephole with wide terrified eyes. On the store interior wall, a calendar shows 
"November 26". A small sign on the store exterior reads "88% of revenue dependent 
on Meta." The reaper looks calm and polite. The founder looks absolutely terrified. 
Founder thought bubble: "Not now. Not today. Please." Comic book style, slightly 
spooky but funny, no photorealism, 1:1 square format.
```

---

**THE DETECTIVE** — Cartoon — Notes App / Long Text

**Concept:** Noir-style cartoon. A private detective who is literally an anthropomorphized email envelope (trench coat, fedora, magnifying glass) sits at a messy detective's desk. Behind him: corkboard covered in customer photos connected by red string, labeled "MISSING: Customers Who Bought in 2023." On the desk: empty coffee cups, Shopify order printout, sticky note: "Last email sent: never."

**Objects / Elements:**
- Envelope detective in trench coat and fedora, holding magnifying glass
- Corkboard: *"MISSING: Customers Who Bought in 2023"* with photos and red string
- Empty coffee cups on desk
- Shopify order printout
- Sticky note: *"Last email sent: never"*
- Thought bubble: *"They're out there. Somewhere. Credit card in hand. But I was never sent to find them."*

**Canva Headline:**
> 40,000 past customers. Zero winback emails sent. They didn't leave — you ghosted them.

**AI Image Prompt (Nano Banana):**
```
Flat 2D cartoon noir illustration, bold black outlines, dark moody color palette 
with amber lamplight, comic style. A cartoon detective character who is an 
anthropomorphized email envelope wearing a brown trench coat and fedora, holding 
a magnifying glass, sits slumped at a messy wooden detective desk. Behind him is 
a corkboard covered in cartoon customer photos connected by red string. The board 
header reads "MISSING: Customers Who Bought in 2023." On the desk are multiple 
empty coffee cups, a printed Shopify order sheet, and a yellow sticky note reading 
"Last email sent: never." Thought bubble: "They're out there. Somewhere. Credit 
card in hand. But I was never sent to find them." Noir lighting, funny tone, 
no photorealism, 1:1 square format.
```

---

### Realistic Concepts (Example: Email Retention Agency)

---

**THE STICKY NOTE** — Realistic — Notes App / Problem Visual

**Concept:** Closed laptop on a desk. One yellow post-it note stuck crookedly on the lid, Sharpie handwriting, three lines. That's the whole ad. No dashboard, no numbers to decode. ICP reads it in 3 seconds and feels called out.

**Objects / Elements:**
- Closed laptop, plain lid
- Yellow post-it stuck slightly crooked with messy Sharpie:
  - *"You have 40K email subscribers."*
  - *"You emailed them twice this year."*
  - *"That's not a list. That's a graveyard."*
- Desk surface visible, slightly messy — coffee ring, pen nearby
- Natural daylight or warm desk lamp

**Canva Headline:**
> Your email list isn't dead. You just stopped talking to it.

**AI Image Prompt (Nano Banana):**
```
Photorealistic image, natural desk lighting. A closed laptop on a wooden desk. 
A bright yellow sticky post-it note stuck slightly crookedly on the laptop lid 
with messy black Sharpie handwriting in three lines:
"You have 40K email subscribers.
You emailed them twice this year.
That's not a list. That's a graveyard."
Desk surface visible — a coffee ring stain and a pen nearby. Warm natural light. 
Shot from slightly above, candid angle, like someone photographed their own desk. 
Raw and unstaged feel. No stock photo aesthetic. Photorealistic, 1:1 square format.
```

---

**THE WHITEBOARD** — Realistic — Whiteboard Ad

**Concept:** A whiteboard with three handwritten lines. No math, no arrows, no circles. Just a plain statement the ICP reads in one pass and feels. The third line is the turn — that's where the brand enters.

**Objects / Elements:**
- Whiteboard, slightly smudged from previous erasing
- Three lines written large in black marker, fast handwriting:
  - *"ecom brands spend $50K/mo acquiring new customers."*
  - *"They email their existing list twice a year."*
  - *"We fix the second part."*
- Blurry home office background
- Marker resting on the whiteboard tray

**Canva Headline:**
> The money you already spent acquiring customers is sitting in your email list doing nothing.

**AI Image Prompt (Nano Banana):**
```
Photorealistic photo of a home office whiteboard, slightly smudged from previous 
erasing. Three lines written large in black dry-erase marker, fast unpolished 
handwriting:
"ecom brands spend $50K/mo acquiring new customers.
They email their existing list twice a year.
We fix the second part."
A dry-erase marker rests on the whiteboard tray below. Blurry home office background 
visible — desk chair, monitor, shelves. Natural window light. Mid-meeting energy, 
raw and real, not staged. Photorealistic, 1:1 square format.
```

---

**THE NAPKIN MATH** — Realistic — Notes App / Long Text

**Concept:** Slightly crumpled restaurant napkin on a wooden table. Pen math done mid-meal. The numbers hit hard. At the bottom: a drawn expressionless face. Pen still resting on the napkin.

**Objects / Elements:**
- White paper restaurant napkin, slightly crumpled
- Pen math written messily:
  - *"Customers who bought once: 44,821"*
  - *"× avg order $90"*
  - *"= $4M sitting in this list"*
  - *""*
  - *"Emails sent to them this year: 2"*
  - *""*
  - *"two."*
- Drawn expressionless face at the bottom (dot eyes, straight line mouth)
- Ballpoint pen resting diagonally across the napkin
- Edge of a water glass visible

**Canva Headline:**
> You have $4 million worth of past customers. You've emailed them twice this year.

**AI Image Prompt (Nano Banana):**
```
Photorealistic overhead shot of a slightly crumpled white paper restaurant napkin 
on a wooden restaurant table. The napkin has handwritten blue pen math written 
messily, mid-meal realization energy:
"Customers who bought once: 44,821
x avg order $90
= $4M sitting in this list

Emails sent to them this year: 2

two."
At the bottom a simple drawn expressionless face (two dots for eyes, straight line 
mouth). A ballpoint pen rests diagonally across the napkin. Soft warm restaurant 
lighting. Edge of a water glass visible at top corner. Slightly overhead angle, 
natural and unstaged. No stock photo look. Photorealistic, 1:1 square format.
```

---

**THE 6AM NOTIFICATION** — Realistic — Instagram UX / Problem Visual

**Concept:** iPhone on a bedside table at 6:14am in a dark bedroom. Screen lit with a Meta notification: "Your ad account has been flagged for review." The phone is the only light in the frame. Three post-it notes on the bedside table: "BFCM = $180K this week", "Meta = 91% of revenue", "build email system ← DO THIS" (unchecked box).

**Objects / Elements:**
- iPhone on wooden bedside table, dark bedroom
- Screen notification: *"Your ad account has been flagged for review."*
- Time on phone: 6:14 AM
- Glass of water and alarm clock reading 6:14
- Edge of white pillow
- Three post-it notes on bedside table:
  - *"BFCM = $180K this week"*
  - *"Meta = 91% of revenue"*
  - *"build email system ← DO THIS"* (unchecked checkbox)

**Canva Headline:**
> This notification hits different when 90% of your revenue lives inside one app.

**AI Image Prompt (Nano Banana):**
```
Photorealistic photo of an iPhone lying on a wooden bedside table in a dark bedroom 
at early morning. The phone screen is lit showing a Meta/Facebook-style notification 
banner reading: "Your ad account has been flagged for review." Time on phone reads 
6:14 AM. The phone screen is the primary light source. Beside the phone: a glass 
of water and a small digital alarm clock also reading 6:14. The edge of a white 
pillow is visible. Three small yellow post-it notes are stuck to the edge of the 
bedside table reading: "BFCM = $180K this week", "Meta = 91% of revenue", and 
"build email system <- DO THIS" with an unchecked checkbox. Intimate, slightly 
anxious mood. Soft phone screen glow. Candid, unstaged. Photorealistic, 
1:1 square format.
```

---

**THE MARKED-UP REPORT** — Realistic — Long Text / Problem Visual

**Concept:** Slightly wrinkled printed report on a desk, grabbed fresh off the printer. Someone has gone at it with a red marker. "THIS IS ON US" written at the top in caps. Active circles, arrows, handwritten margin notes. Red marker uncapped lying across the paper.

**Objects / Elements:**
- Slightly wrinkled printed white paper report
- Klaviyo-style stats: *"Subscribers: 53,412"* and *"Active Campaigns This Month: 0"*
- Red marker work:
  - Large circle around *"Active Campaigns This Month: 0"*
  - Handwritten margin note: *"we paid $47 each to get these people"*
  - Circle around subscriber count
  - Caps at top of page: *"THIS IS ON US"*
- Uncapped red marker resting across the paper
- Edge of a keyboard visible

**Canva Headline:**
> $2.5 million in acquisition spend. Zero follow-up. This is on us.

**AI Image Prompt (Nano Banana):**
```
Photorealistic overhead photo of a slightly wrinkled printed white paper report 
on a wooden office desk. The report resembles an email marketing analytics page 
showing "Subscribers: 53,412" and "Active Campaigns This Month: 0". Marked up 
heavily with red marker: a large red circle around "Active Campaigns This Month: 0", 
handwritten note in the margin reading "we paid $47 each to get these people", 
another red circle around the subscriber count, and written in red capitals at 
the top: "THIS IS ON US". An uncapped red marker rests diagonally across the paper. 
Warm office desk lighting. Edge of a keyboard visible at top of frame. Raw and 
urgent feel, printed and reacted to in real time. No stock photo aesthetic. 
Photorealistic, 1:1 square format.
```

---

### Editorial Concepts — Style C (Open Seats / Scarcity Seat)

These use the trade-announcement layout. The headline pattern and split-photo structure are what drive performance. Adapt numbers and qualifier to client.

---

**THE OPEN SEATS ANNOUNCEMENT** — Editorial — Open Seats / Scarcity Seat (validated on a B2B SaaS account)

**Concept:** Mimics a trade publication notice. A company is "looking for" a small, specific number of qualified businesses — not selling, selecting. The self-qualification mechanism is the entire hook: ICP reads the headline and immediately asks "am I one of those 8?" The split image (founder left, industry event right) signals "real person, real traction" without a single word of copy doing that work.

**Layout / Elements:**
- **Header row:** Company logo (left) — Date (right, e.g. "Nov 4, 2025"). Clean, editorial.
- **Headline (bold, large, dark font, NOT brand font):** *"We're Looking For [8] [Hyper-Specific Qualifier] Seeking [Specific Outcome or Solution]"*
- **Subheadline (smaller, regular weight):** *"See Why [1,300+] [ICP Descriptor] [Result Verb] With [Product Name]"*
- **Split image row (two photos, no border, no shadow):**
  - LEFT: Founder/authority figure. Candid event or casual office shot — not a headshot. Clean outfit, direct gaze, real environment.
  - RIGHT: Proof world. Conference booth, client meeting, industry event, product in real-world use. People in motion, not posed.

**Key rules for this format:**
- The number in the headline must be 6–12. Smaller = stronger. "8" outperforms "limited spots" every time.
- The qualifier must be identity-level specific. Not "businesses" — "Healthcare enterprises seeking HIPAA-compliant eCommerce."
- The two photos must NOT match in lighting or composition — intentional mismatch signals real, not staged.
- No polish. No brand colors in the image. White or off-white background only.

**Canva Headline (the ad headline is built in Canva, not an overlay — it IS the headline above the images):**
> We're Looking For [N] [Hyper-Specific Qualifier] Seeking [Specific Outcome]

**AI Image Prompts (generate each photo separately, then place in Canva):**

Left photo:
```
Candid photorealistic photo of a [founder/authority figure description — e.g. "man 
in his mid-30s, white outfit, confident relaxed posture"] in a [real environment — 
e.g. "modern office stairwell" or "event corridor"]. Natural light, slightly 
imperfect composition. NOT a professional headshot. Arms crossed or hands in 
pockets, casual but authoritative. Real-world feel, no studio aesthetic. 
Portrait orientation cropped to square.
```

Right photo:
```
Photorealistic photo of [proof environment — e.g. "two professionals at a trade 
show booth with branded signage and a demo screen"]. Candid mid-action shot. Real 
people, natural expressions, mid-conversation energy. Industry event or office 
setting. No stock photo aesthetic, no posed smiling. Natural lighting. 
Square format.
```

**Canva build notes:**
- Header: Logo left, date right. Small text, light gray or black.
- Headline: Bold serif or heavy sans-serif. Black or very dark navy. NOT brand color.
- Subheadline: Regular weight, ~60% size of headline. Dark gray.
- Two photos: equal width, placed side by side below the text. No borders, no drop shadows, no rounded corners.
- Overall background: white or off-white (#F8F8F8). No gradients. No decorative elements.

---

## Non-Negotiables

- Never use stock images or generic AI scenes — every scene must be specific and grounded
- Never suggest Dynamic Creative
- CTA must match the funnel stage — never default to "Learn More" on a conversion ad
- Qualify the audience in the copy when the offer targets a specific segment
- Video briefs always include first-frame aesthetic — not optional
- All static concepts must include a ready-to-paste AI image prompt for Nano Banana
- Canva headline is always a separate line — never baked into the AI prompt as the only text

# Visual Appeal Ranker: Task Descriptions

## How Tasks Work in This Function

This is a depth-0 vector function. Every task is a `vector.completion`. Each task presents the ensemble with the same set of dating profiles as response options but asks it to evaluate and rank them through a different lens. The ensemble's LLMs vote on which profile is strongest for that particular dimension, producing a score vector (summing to ~1) where each element corresponds to one profile.

The function's final output is the **weighted average** of all task output vectors, with weights determined by the profile. This means each task contributes an independent "opinion" on the ranking, and the profile learns how much each opinion should matter.

Each task below is a single vector completion. The `responses` are the profiles themselves (each profile's pictures, bio, and metadata presented as one response option). The `messages` contain a system/user prompt that directs the ensemble to focus on a specific evaluation criterion. The `output` expression is `output['scores']` — the raw score vector, which already has the correct shape (length = number of profiles, sums to ~1).

---

## Task 1: Photo Aesthetic Quality

**What it evaluates:** The technical and artistic quality of each profile's photographs, considered as images independent of the person in them.

**What the prompt directs the ensemble to assess:**
- Composition — intentional framing, rule of thirds, subject placement, cropping
- Lighting — natural vs harsh, golden hour vs fluorescent, flattering vs accidental
- Color and tone — cohesive palette, appropriate saturation, subtle vs aggressive filtering
- Resolution and sharpness — crisp images vs pixelated or blurry screenshots
- Background and environment — clean/interesting backgrounds that complement the subject vs chaotic/cluttered scenes that compete with it

**Why this is a separate task:** Photo quality is the most objective of the five dimensions. A well-composed, well-lit photograph is identifiable regardless of who is in it. Isolating this assessment lets the ensemble focus purely on photographic craft without being distracted by personal presentation questions.

**What a high score means:** The profile contains photographs that are technically well-executed — good light, clean composition, appropriate resolution, and visually pleasing settings. The images look like someone thought about them before pressing the shutter.

---

## Task 2: Grooming and Personal Presentation

**What it evaluates:** The effort and care the person has invested in their physical self-presentation as visible in their photographs.

**What the prompt directs the ensemble to assess:**
- Personal grooming — well-maintained hair, neat facial hair or clean shave, thoughtful makeup if worn
- Hygiene signals — clean and unwrinkled clothing, overall neatness
- Posture and body language confidence — standing tall, open posture, engaged presence vs slouching, crossed arms, disengaged demeanor
- Consistency across photos — whether the grooming quality is maintained across the entire set, or if one polished image is surrounded by careless ones
- Context-appropriate grooming — windswept hair is fine for a hiking photo; the same hair in a formal setting is not

**Why this is a separate task:** Grooming is about *effort*, not beauty. It is the most direct measure of whether someone curated their profile deliberately. Separating it from aesthetic quality ensures the ensemble evaluates the person's presentation choices rather than the camera's technical output.

**What a high score means:** The person in the photographs consistently looks like they prepared for the photos with care. Their grooming is appropriate to the context of each image, and the quality is consistent across the set. They project self-respect and intentionality.

---

## Task 3: Style and Fashion Sense

**What it evaluates:** The expressiveness, cohesion, and intentionality of the person's clothing and accessories across their photo set.

**What the prompt directs the ensemble to assess:**
- Clothing fit — garments that relate well to the body, neither too tight nor too loose
- Outfit cohesion — colors, textures, and pieces that work together as a deliberate whole
- Context-appropriateness — clothing that matches the setting and activity
- Accessories and details — thoughtful use of watches, jewelry, hats, glasses, bags as expressive elements
- Personal aesthetic — the presence of a recognizable, consistent personal style across photos, whether conventional or unconventional

**Why this is a separate task:** Style is the *expressive* layer of presentation. Where grooming measures effort, style measures taste and self-knowledge. A person can be well-groomed but unstylish (generic, safe, unremarkable) or stylish but poorly groomed (great outfit, wrinkled and stained). These are different signals and must be scored independently so the profile can learn their relative importance.

**What a high score means:** The person demonstrates a point of view through their clothing. Their outfits are cohesive, context-appropriate, and distinctly *theirs*. Whether minimalist, streetwear, classic, or eclectic, the aesthetic is intentional and consistent.

---

## Task 4: Photo Collection Variety and Completeness

**What it evaluates:** The diversity, range, and storytelling quality of the photo set as a whole, rather than the quality of any individual image.

**What the prompt directs the ensemble to assess:**
- Activity diversity — photos showing the person in different situations (outdoors, social events, hobbies, travel, dining)
- Setting diversity — mix of indoor/outdoor, urban/natural, different times of day, different locations
- Angle and distance variety — close-ups, medium shots, full-body shots, candid and posed, front-facing and profile
- Social context — at least some photos with others or in social settings, balanced against clear identification of the profile owner
- Collection size and redundancy — enough photos to feel complete (3-6 ideal) without redundant near-duplicates
- Consistent quality floor — every image in the set meeting a minimum quality standard, not just the lead photo

**Why this is a separate task:** A single great photo could be a lucky accident. The collection is what tells the viewer who this person actually is. This task evaluates the *editorial judgment* behind the photo set — which images were chosen, how they complement each other, and whether together they paint a full picture. This is orthogonal to how good any individual photo looks.

**What a high score means:** The photo set feels like a curated portfolio. The viewer comes away with a three-dimensional sense of the person — what they do, where they go, how they look from multiple angles. No two photos serve the same purpose. There are no throwaway images dragging down the set.

---

## Task 5: Authenticity and Naturalness

**What it evaluates:** How genuine, approachable, and real the person appears in their photographs — the opposite of staged, over-produced, or artificially enhanced.

**What the prompt directs the ensemble to assess:**
- Authentic expression — genuine smiles that reach the eyes, candid laughter, natural emotion vs held/forced/performative expressions
- Posing naturalness — the sweet spot between completely candid and fully staged; images that feel effortless even if effort was involved
- Cliche avoidance — absence of dating-profile tropes (bathroom mirror selfies, fish photos, gym flexes, every-photo-in-sunglasses) that signal zero creative effort
- Editing honesty — absence of heavy filters, skin smoothing, face-altering effects, or obvious retouching that signals insecurity and deception
- Eye contact and engagement — at least some photos where the person looks directly at the camera, creating connection with the viewer
- Body language openness — uncrossed arms, relaxed hands, forward orientation, inviting posture vs closed-off, guarded, or distant positioning

**Why this is a separate task:** This is the single most important dimension. Authenticity is a *multiplier* — it makes every other quality more believable and appealing. A technically imperfect photo that captures a genuine moment will always outrank a technically perfect photo that feels staged. Isolating authenticity as its own task ensures the ensemble gives it a dedicated, undiluted evaluation, and the profile can learn to weight it accordingly (likely the highest weight).

**What a high score means:** The person in the photographs feels *real*. You believe the smile. You feel like you're seeing who they actually are, not a performance. The photos invite connection rather than demanding admiration.

---

## Task 6: Holistic Visual Appeal (Tiebreaker)

**What it evaluates:** The overall first-impression visual appeal of each profile, considered as a complete package — photos, bio, and metadata together.

**What the prompt directs the ensemble to assess:**
- Overall first impression — which profile would a viewer most want to learn more about?
- Photo-bio congruence — does the written bio complement and reinforce the visual presentation, or does it create dissonance?
- Bio quality as visual element — is the bio specific, well-crafted, and readable, or generic, empty, and forgettable?
- Gestalt quality — the intangible "this profile just works" quality that emerges when all elements align
- Comparative ranking — which profile, taken as a complete dating profile, is the most visually compelling?

**Why this is a separate task:** The first five tasks decompose visual appeal into orthogonal dimensions. But the whole is not just the sum of parts. A profile can score moderately on every individual dimension yet feel *exceptional* as a complete package because everything is congruent and tells a unified story. Conversely, a profile can have one standout dimension (stunning photos) but feel hollow overall (empty bio, no variety). This holistic task captures the emergent quality that decomposition misses. It also serves as a natural tiebreaker when dimensional tasks disagree.

**What a high score means:** This is the profile you'd show someone as an example of "a great dating profile." Everything works together. The photos are good, the person looks genuine, the bio adds something, and the overall impression is one of an appealing, approachable human being who put thought into how they present themselves.

---

## How the Tasks Combine

Each task produces a score vector of the same length (one score per profile, summing to ~1). The function's final output is the weighted average of these six vectors. The profile's task weights determine how much each dimension matters.

The expected weight hierarchy (which profile training should converge toward):

| Task | Expected Relative Weight | Rationale |
|------|--------------------------|-----------|
| Task 5: Authenticity | Highest | The multiplier that makes everything else believable |
| Task 6: Holistic Appeal | High | Captures the gestalt; serves as tiebreaker |
| Task 1: Photo Aesthetics | Medium-High | Technical quality is immediately visible |
| Task 2: Grooming | Medium | Effort signal; necessary but not sufficient |
| Task 4: Collection Variety | Medium-Low | Breadth of evidence; important but secondary |
| Task 3: Style/Fashion | Lower | Expressive layer; distinguishes good from great |

This hierarchy is a starting hypothesis. The profile training process may discover a different optimal weighting based on real data. That is the point — the function defines *what* to evaluate, and the profile learns *how much each evaluation matters*.

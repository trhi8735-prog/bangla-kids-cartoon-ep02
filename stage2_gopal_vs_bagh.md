# Stage 2 Production Package: গোপাল vs চতুর বাঘ: উড়ন্ত হাঁড়ি! 🍯

- **Series:** ছোট গোপাল আর বাংলার মজার গল্প (*Chhoto Gopal & Friends*)
- **Target Duration:** **7:53** (7–8 minutes, including 4.0s Signature Title Card + 8.0s End-Screen & Iris-Out)
- **Verified Spoken Word Count:** **986 Bengali words** (`7.58 min` spoken @ 130 wpm; **56 cues `#01–#56`**)
- **Audience:** Ages 4–10 (100% kid-safe slapstick comedy — dizzy stars, haystacks, dust puffs, mud splashes, bouncy bonks; zero violence/gore)
- **Art Style:** 100% Pure Procedural PyCairo 2D Rural Bengal (sharp + Gaussian bokeh layers, pastel mood-shift backdrops, soft colored lineart `#3D2314` / `#4A2545`, *তালগাছ* palms, mud huts with *আলপনা*, earthen pots, bamboo bridge, mango-leaf framing)

---

## Section 1: Cast, Recurring Character Bible & Locked TTS Voice Registry

### 1.1 Signature Opening Title Card Spec (4.0 Seconds — 0:00–0:04)
- **Visual:** Warm golden-mango sunrise sky gradient (`#FFE082` → `#FFB74D` → `#FF8A65`), drifting mango-leaf foreground frame (`#2E7D32`), village *তালগাছ* silhouettes, glowing clay *উড়ন্ত হাঁড়ি* spinning at center with sparkle trail (`#FFF176` / `#FFFFFF`), bold PangoCairo **Noto Sans Bengali** title bounce-in: **`গোপাল vs চতুর বাঘ`** + ribbon badge **`উড়ন্ত হাঁড়ি!`**
- **Audio:** Permanent 4.0s Series Theme Jingle (bouncy tabla + bansuri flute + xylophone sparkle run — no voice clash).
- **Corner-Switching Watermark:** **`@ChhotoGopalBangla`** (35% opacity pill) switching gently **Top-Right → Top-Left → Top-Right** every **2.5 minutes** (`0:00`, `2:30`, `5:00`).

### 1.2 Recurring Characters & Hex Color Bible

| Character | Role | Fixed Visual Traits & Accessories | Locked Hex Palette | Lineart | Catchphrase |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ছোট গোপাল** (*Chhoto Gopal*) | Hero / Clever Kid Trickster | Round cheerful face, spiky side tuft, rosy blush cheeks (`#FF8A80`), tiny red gamchha headband, crisp dhoti-kurta, carrying the glowing **লাল ফিতে বাঁধা মাটির হাঁড়ি** (red-ribbon clay pot) | Skin `#F6C89F`, Kurta `#FFF8E1`, Dhoti `#4FC3F7`, Gamchha/Ribbon `#E53935`, Blush `#FF8A80` | `#3D2314` (soft warm brown) | *"মাথা থাকলে সবই সোজা!"* |
| **ডোরা বাঘ** (*Dora Bagh*) | Boastful Comic Antagonist | Chubby proud Bengal tiger, bouncy tail, goofy bushy eyebrows, tiny gold crown-cap crooked on one ear, huge grinning jaw (heart-tongue laugh, fury glowing yellow eyes) | Fur `#FF9800`, Stripes `#4E2A0E`, Belly/Muzzle `#FFF3E0`, Crown `#FFD54F`, Nose `#D84315`, Tongue `#F06292` | `#4A2545` (soft plum-dark) | *"হুঁ! বনের রাজা ডোরার সামনে কেউ টেকে না!"* |
| **হাবু ছাগল** (*Habu Chhagol*) | Goofy Sidekick Goat | Bouncy cream goat with tiny curved horns, floppy ears, red scarf bell-collar, huge expressive cartoon eyes, wobbly knees when scared | Fur `#FAF0DC`, Spots `#BCAAA4`, Scarf `#EF5350`, Bell `#FFCA28`, Hooves `#5D4037`, Blush `#FFAB91` | `#3D2314` (soft warm brown) | *"ম্যাঁ-ম্যাঁ-ম্যাঁ! এবার আমাদের কী হবে রে!"* |
| **Prop: উড়ন্ত হাঁড়ি** | MacGuffin | Terracotta clay pot painted with white *আলপনা* swirls, tied with glowing red silk ribbon; actually packed with springy cotton puffs, marigold petals & 1 giant bouncy paper spring! | Clay `#C6693E`, Rim `#8D3E1C`, Alpana `#FFF8E1`, Ribbon `#E53935`, Glow `#FFE082` | `#3D2314` | — |

### 1.3 Locked `edge-tts` Voice Registry (Permanent Series IDs)

> **Environment Note:** Stage 3 uses the installed `edge-tts` Bengali neural voices (4 completely distinct base voices — zero voice overlap). Every voice is locked with fixed `rate` and `pitch` parameters so characters sound identical across every episode.

| Speaker | Locked `edge-tts` Voice ID | Rate | Pitch | Acting & Delivery Style |
| :--- | :--- | :---: | :---: | :--- |
| **কথক (Narrator)** | `bn-BD-NabanitaNeural` | `+4%` | `+0Hz` | Warm, lively TV storyteller (*দাদুমণি* meets cartoon host), crisp pacing, zero early pauses. |
| **ছোট গোপাল (Gopal)** | `bn-IN-TanishaaNeural` | `+8%` | `+20Hz` | Bright, cheeky, confident little boy trickster; playful smile in every line. |
| **ডোরা বাঘ (Dora Bagh)** | `bn-IN-BashkarNeural` | `-6%` | `-18Hz` | Booming, boastful, goofy villain bass; hilarious when confused or dizzy. |
| **হাবু ছাগল (Habu Chhagol)** | `bn-BD-PradeepNeural` | `+10%` | `+16Hz` | Bouncy, panicky, lovable comic-relief sidekick with speedy comedic reactions. |

---

## Section 2: Shot-by-Shot Micro-Retention 2D Storyboard (0:00 – 7:53)

> Every cut is **6–12 seconds** (TV-style Wide / Medium / Close-Up rhythm). All backgrounds are **100% pure procedural PyCairo 2D Rural Bengal** (`bg_designer.py`). All SFX are **real musical cartoon SFX** from `sfx_library/` — **zero mouth-made SFX**.

| Shot # | Timecode | Framing & Camera | Procedural 2D Background & Visual Staging | Character Action, VFX & Micro-Retention Overlay | Musical SFX & BGM Cue |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **01** | `0:00–0:04` | Full Title Card | `title_sunrise` — Golden sunrise Bengal sky, mango leaves, *তালগাছ*, glowing spinning clay pot | Signature bouncing title **`গোপাল vs চতুর বাঘ: উড়ন্ত হাঁড়ি!`** | `theme_jingle` (tabla + bansuri + sparkle chimes) |
| **02** | `0:04–0:14` | **Wide → Crash Zoom** | `bridge_day` — Bamboo bridge over sparkling canal, mud huts with *আলপনা*, banyan tree | **HOOK:** ডোরা বাঘ slams paw on bridge blocking cart of *রসগোল্লা*! হাবু jumps into a tree branch! | `[SFX: drum_thud]` `[BGM: chase_upbeat]` |
| **03** | `0:14–0:27` | **Medium VS Split** | `vs_split` — High-contrast diagonal Orange `#FF7043` vs Teal `#26A69A` | Left: **ছোট গোপাল** smirking with glowing pot. Right: **ডোরা বাঘ** flexing. Comic spark lightning bolt + Bengali **Nameplates** slide in! | `[SFX: brass_fanfare + spring_jump]` |
| **04** | `0:27–0:42` | **Wide Tracking** | `bridge_day` — Village dirt road (1-point perspective), earthen pots, swaying *তালগাছ* | গোপাল walks in calm & bouncy holding red-ribbon pot; হাবু peeks from behind a clay jar shaking. | `[SFX: woodblock_tiptoe + magical_chime]` |
| **05** | `0:42–0:55` | **Close-Up → Pastel Mood** | `pastel_pink` — Wavy radial backdrop + bokeh | ডোরা boasts he can eat 100 *রসগোল্লা* in one gulp! Eyes spin with *রসগোল্লা* hearts! Bubble: **`লোভ!`** | `[SFX: harp_glissando + slide_whistle_up]` |
| **06** | `0:55–1:05` | **Medium Two-Shot** | `bridge_day` — Golden sunbeams, drifting cotton clouds | **PLAN LAUNCHES (0:55):** গোপাল lifts the glowing pot with a fake magical halo! হাবু waves a tiny warning hoof. | `[SFX: xylophone_up]` `[BGM: trickster_pizzicato]` |
| **07** | `1:05–1:19` | **PiP Zoom Callout** | `bridge_day` + circular **PiP Zoom Box** on the painted *আলপনা* ribbon | Inside PiP: shimmering golden arrows spin around the clay lid. **2D Gauge:** `জাদু মিটার: 100%!` | `[SFX: marimba_ding]` |
| **08** | `1:19–1:30` | **Close-Up Reaction** | `pastel_mint` — Mood-shift backdrop behind হাবু | **SERIES CALLBACK GAG:** Thought bubble flashes *টুনটুনি ও শিয়াল* running from *ঝাল মুড়ি* with steam ears! Bubble: **`আবার?`** | `[SFX: slide_whistle_up + rimshot]` |
| **09** | `1:30–1:47` | **Wide → Medium** | `courtyard_day` — Village courtyard beside mud hut, mango tree | ডোরা puffs chest bragging about 1,000 *রসগোল্লা*; গোপাল announces **"তিনটি রাজকীয় পরীক্ষা"** (Rule-of-Three setup!). | `[SFX: brass_fanfare]` |
| **10** | `1:47–2:12` | **Wide + Cutaway** | `courtyard_day` + **2D Cutaway Bubble** showing bouncy haystack target | **TEST 1 (Problem→Fix):** গোপাল balances a clay pot on ডোরা's head while হাবু drags over a soft haystack! ডোরা hops like a frog trying to keep his crooked crown still! | `[SFX: boing]` `[BGM: circus_chase]` |
| **11** | `2:12–2:38` | **Close-Up → Wide Crash** | `courtyard_day` → dust-puff burst foreground | ডোরা wobbles, juggles pot, lands in the soft **খড়ের গাদা** with only his striped tail wagging! Pretends he was "resting"! Dizzy stars orbit head! | `[SFX: whistle_fall + pillow_bonk + dizzy_bells]` |
| **12** | `2:38–2:47` | **In-Action Medium** | `courtyard_day` with cheering হাবু | **3-SEC NON-STOPPING MICRO-CTA + COMMENT QUIZ #1:** Floating **Like + Comment + Share** pill slides across bottom-right while হাবু asks *"পাশ না ফেল?"* | `[SFX: ui_pop_chime]` |
| **13** | `2:47–3:05` | **Medium Close-Up** | `mango_grove` — Shady mango grove, sunbeams through leaves | **NEW PROBLEM:** ডোরা sneezes hay dust, glowing **Fury Eyes** (`#FFF176`) flare! হাবু nervously hides behind a *tiny* mango leaf! | `[SFX: timpani_roll + camera_click]` |
| **14** | `3:05–3:24` | **6-Panel Comic Split** | Vibrant 6-panel comic grid (Yellow, Teal, Peach, Mint, Coral, Lavender) | Panel 1: গোপাল winks; Panel 2: ডোরা squints; Panel 3: হাবু trembles; Panel 4: Pot wobbles; Panel 5: Colorful butterfly lands; Panel 6: গোপাল holds stopwatch! | `[SFX: xylophone_zip + marimba_ding]` |
| **15** | `3:24–3:56` | **Wide Action** | `courtyard_day` — Spinning painted *আলপনা* circle | **TEST 2:** **"এক পায়ে ঘুরে গান গাও!"** ডোরা spins flapping paws like a duck, singing off-key & seeing *"দুটো চাঁদ আর তিনটে গোপাল!"* **2D Gauge:** `ঘূর্ণি স্পিড: MAX!` | `[SFX: flute_trill + woodblock_clatter]` |
| **16** | `3:56–4:16` | **Medium Slapstick** | `pond_bank` — Shallow lotus mud puddle | Butterfly tickles nose → big sneeze → ডোরা lands sitting in mud puddle wearing a **lotus leaf hat**! হাবু laughs hard (heart-tongue)! | `[SFX: mud_splash + trombone_wahwah]` |
| **17** | `4:16–4:34` | **Close-Up Two-Shot** | `bridge_sunset` — Glowing golden-orange afternoon light | **UNDERDOG TWIST / PROBLEM #3:** Muddy ডোরা refuses to wait—grabs the ribbon! হাবু panics! | `[SFX: dramatic_gong + timpani_roll]` |
| **18** | `4:34–4:54` | **Medium → Close-Up** | `bridge_sunset` — Warm sunset *তালগাছ* silhouettes | **গোপাল's উল্টো চাল (Genius Twist):** গোপাল warns shouting shrinks the magic and grumpy words turn *রসগোল্লা* into dry pebbles! ডোরা whispers in tiny "cat voice"! | `[SFX: harp_mystery]` `[BGM: heist_comedy]` |
| **19** | `4:54–5:15` | **Wide Slapstick Heist** | `pond_bank` → `bridge_sunset` | **TEST 3 (Secret Swap):** Blindfolded ডোরা tiptoes politely while গোপাল & হাবু silently push the real *রসগোল্লা* cart safely across the bamboo bridge! | `[SFX: woodblock_tiptoe + marimba_ding]` |
| **20** | `5:15–5:41` | **Medium Zoom** | `pond_bank` with **2D Glowing Magic Portal** swirl | **SHORTS CLIP HIGHLIGHT (5:15–5:51):** Blindfolded ডোরা sweet-talks & kisses the pot! **COMMENT QUIZ #2** pops up smoothly! Countdown: *"তিন, দুই, এক!"* | `[SFX: portal_whoosh + timpani_roll]` |
| **21** | `5:41–5:51` | **Extreme Close-Up → Wide** | Explosion of **Marigold Petals + Cotton Puffs** across pastel sky | ডোরা unties ribbon — **POP!** Giant bouncy paper spring, marigold confetti, and cotton puffs burst out! *(SHORTS CLIP END)* | `[SFX: party_popper + boing]` |
| **22** | `5:51–6:14` | **Close-Up Reaction** | `pastel_blue` — Wavy mood-shift backdrop | Marigold petal sits on ডোরা's nose! Jaw drops! হাবু holds wooden sign: **"খালি হাঁড়ি!"** গোপাল explains the real cart is safely home! | `[SFX: slide_whistle_down + duck_honk + xylophone_up]` |
| **23** | `6:14–6:32` | **Wide Chase Finale** | `pond_bank` → `courtyard_lantern` sunset | ডোরা chases his own tail trying to catch petals—trips softly into lush grass! Tummy rumbles loudly as he sits sheepishly. | `[SFX: bongo_roll + tummy_rumble]` `[BGM: folk_pop_happy]` |
| **24** | `6:32–7:07` | **Medium Warm Sharing** | `courtyard_lantern` — Mud huts bathed in golden lantern glow | ডোরা politely admits he was hungry & sorry. গোপাল hands him two real warm *রসগোল্লা*! হাবু shares a ripe sweet mango (joking *"আমার ঘাস ছোঁবে না!"*). | `[SFX: marimba_ding + goat_bell]` |
| **25** | `7:07–7:20` | **Medium Group Shot** | `courtyard_lantern` with drifting sparkles & fireflies | **MORAL LESSON (নৈতিক শিক্ষা):** All three eat happily! Golden banner: **`নৈতিক শিক্ষা: লোভ নয়, বুদ্ধি আর ভাগ করে নেওয়ায় আসল জয়!`** | `[SFX: sparkle_cascade]` `[BGM: bansuri_outro]` |
| **26** | `7:20–7:45` | **Medium → Wave** | `bridge_sunset` — Lanterns glowing over canal | **IN-CHARACTER OUTRO + TEASER:** All three wave! Like/Share/Subscribe/Comment callout. **8s TEASER** hints at *ভলু ভাল্লুক ও রানি মৌমাছি*! | `[SFX: ui_pop_chime + goat_bell]` |
| **27** | `7:45–7:53` | **End-Screen + Iris-Out** | `endscreen` — Left: "Next Episode Box", Right: "Subscribe Circle" | Silhouette of *রানি মৌমাছি* & *ভলু ভাল্লুক* buzzing over a honey pot! Iris-out closes onto গোপাল's smiling face! | `[SFX: sparkle_cascade + iris_whoosh]` |

---

## Section 3: Complete Zero-Skip Multi-Character Script (Bengali Script)

> **Audio Rule Check:**
> - **ZERO mouth-made SFX** inside spoken lines (no টং, বোয়িং, ধপাস, ফুস, ঠাস, ঝনাৎ, দুম, ফটাস, ক্রিং, টিরিং). All comic hits use real musical cartoon SFX from `sfx_library/` (`[SFX: ...]`).
> - **ZERO narrator pauses in the first 90 seconds (`0:00–1:30`).**
> - `<laugh>`, `<sigh>`, `<short pause>` tags mark expressive acting beats (stripped from Section 4 and stored in optional `act_tag` inside `script_cues.json`).

---

### Scene 1 — Opening Title Card & Instant Bridge Hook (`0:00–1:05`)

`[BGM: theme_jingle]` *(4.0s Title Card)* → `[BGM: chase_upbeat]`

**#01 — কথক (0:04):** [SFX: drum_thud] সকাল থেকেই সোনারপুরের বাঁশের সাঁকোর ওপর বিশাল গণ্ডগোল! গ্রামের সবচেয়ে বড় ডোরা বাঘ রাস্তা আটকে দাঁড়িয়ে আছে।
**#02 — ডোরা বাঘ (0:12):** হুঁ! বনের রাজা ডোরার সামনে কেউ টেকে না! [SFX: brass_fanfare] এই সাঁকো পার হতে হলে আগে আমার জন্য একশোটা গরম রসগোল্লা আনো!
**#03 — হাবু ছাগল (0:21):** [SFX: spring_jump] ওরে বাবা রে! ম্যাঁ-ম্যাঁ-ম্যাঁ! গোপাল রে, আমাদের তো আজ মিষ্টি শেষ! এখন আমরা কীভাবে ফিরব রে?
**#04 — ছোট গোপাল (0:29):** [SFX: woodblock_tiptoe] আরে হাবু, অত কাঁপিস না! মাথা থাকলে সবই সোজা! দেখ তো আমার হাতে কী আছে!
**#05 — কথক (0:36):** [SFX: magical_chime] ছোট্ট গোপাল একহাতে লাল ফিতে বাঁধা ঝকঝকে একটা মাটির হাঁড়ি নিয়ে এগিয়ে এল। হাঁড়ির গায়ে সাদা আলপনা আর মিষ্টি সোনালি আলো!
**#06 — ডোরা বাঘ (0:45):** [SFX: harp_glissando] ওরে বাপরে! ওর ভেতরে কী আছে গোপাল? নিশ্চয়ই হাঁড়ি ভরা ক্ষীর আর রসগোল্লা! আমি তো এক ঢোঁকেই একশোটা খেতে পারি! দাও, সব আমাকে দাও!
**#07 — ছোট গোপাল (0:56):** [SFX: xylophone_up] আস্তে আস্তে বাঘমামা! এটা সাধারণ হাঁড়ি না। এটা হলো সোনারপুরের জাদুর উড়ন্ত হাঁড়ি! যা চাইবে, তাই উড়ে বেরিয়ে আসবে!

### Scene 2 — The Magic Pitch, Callback Gag & Rule-of-Three Test 1 (`1:05–2:47`)

`[BGM: trickster_pizzicato]`

**#08 — কথক (1:05):** [SFX: marimba_ding] ডোরা বাঘের চোখ দুটো রসগোল্লার মতো গোল হয়ে গেল! সে তো জিভ বের করে হাঁড়ির দিকে তাকিয়ে আছে।
**#09 — হাবু ছাগল (1:14):** [SFX: slide_whistle_up, rimshot] আরে গোপাল! গত সপ্তাহে যেমন টুনটুনি আর শিয়ালের ঝাল মুড়ির কাণ্ডে আমাদের কান দিয়ে ধোঁয়া বেরিয়েছিল, আজ আবার কী নতুন ফন্দি করছিস?
**#10 — ছোট গোপাল (1:24):** <laugh> চুপ থাক হাবু! আজ আর ঝাল মুড়ি না, আজ বাঘমামা নিজেই নাচবেন! শুধু একটু চোখ খুলে মজাটা দেখ! [SFX: marimba_ding]
**#11 — ডোরা বাঘ (1:32):** কী বললি? এই হাঁড়ি আমার হলে একশোটা কেন, এক হাজারটা রসগোল্লা পাব! এখুনি দাও আমাকে!
**#12 — ছোট গোপাল (1:39):** দেব বাঘমামা, কিন্তু একটা শর্ত! জাদুর হাঁড়ি শুধু রাজকীয় পরীক্ষা পার হলেই খোলে। মাত্র তিনটে সহজ পরীক্ষা!
**#13 — কথক (1:47):** [SFX: brass_fanfare] প্রথম পরীক্ষা শুরু! গোপাল বাঘমামার মাথায় একটা মাটির কলসি বসিয়ে দিল, আর হাবু দৌড়ে একটা খড়ের গাদা টেনে আনল।
**#14 — ছোট গোপাল (1:56):** বাঘমামা, এখন হাঁড়িটা জাদু দেখাবে! তুমি নাকের ওপর এই কলসি রেখে ব্যাঙের মতো তিনবার লাফাও! খবরদার, তোমার সোনার মুকুট যেন নড়ে না যায়!
**#15 — ডোরা বাঘ (2:06):** ব্যাঙের মতো? হুঁ, বনের রাজার কাছে এটা কোনো ব্যাপারই না! দেখো আমার দারুণ লাফ! [SFX: boing]
**#16 — কথক (2:13):** [SFX: whistle_fall, pillow_bonk, dizzy_bells] এক লাফ, দুই লাফ, আর তিন নম্বর লাফেই বাঘমামা গোল্লায়! কলসিটা মাথায় নাচতে লাগল, আর বাঘমামা সোজা গিয়ে পড়লেন নরম খড়ের গাদার ভেতর!
**#17 — হাবু ছাগল (2:24):** <laugh> ওরে বাপরে! বাঘমামাকে তো পুরো হলুদ খড়ের পাহাড় লাগছে! খড়ের ভেতর থেকে শুধু লেজটা নড়ছে! [SFX: goat_bell]
**#18 — ডোরা বাঘ (2:32):** হুঁ! আমি মোটেও পড়িনি! আমি তো খড়ের নরম বিছানায় একটু আরাম করে বিশ্রাম নিচ্ছিলাম!
**#19 — হাবু ছাগল (2:38):** <laugh> [SFX: ui_pop_chime] বন্ধুরা! বাঘমামার খড়ে পড়া দেখে মজা পেলে তাড়াতাড়ি লাইক করে দাও! আর কমেন্টে লেখো, বাঘমামা প্রথম পরীক্ষায় পাশ না ফেল?

*(Fast 3s non-stopping Micro-CTA + Comment Quiz #1 complete in-action!)*

### Scene 3 — Suspicion, 6-Panel Reaction & Rule-of-Three Test 2 (`2:47–4:16`)

`[BGM: circus_chase]`

**#20 — ডোরা বাঘ (2:47):** [SFX: timpani_roll] উফ! খড় ঢুকে গেল নাকে! গোপাল, তুমি কি আমার সাথে মজা করছো? খুলে দেখাও হাঁড়ির ভেতরে কী আছে!
**#21 — কথক (2:56):** বাঘমামার চোখ রাগে জ্বলে উঠল! হাবু ভয়ে কাঁপতে কাঁপতে একটা ছোট্ট আমপাতার পেছনে লুকিয়ে পড়ল। [SFX: camera_click, xylophone_zip]
**#22 — হাবু ছাগল (3:03):** ম্যাঁ-ম্যাঁ-ম্যাঁ! গোপাল, বাঘমামার রাগ দেখে আমার শিং দুটোও কাঁপছে! এবার বোধহয় পালাতে হবে রে!
**#23 — ছোট গোপাল (3:10):** আরে না না বাঘমামা! হাঁড়ি তো এইমাত্র নড়ে উঠল! দেখো, ওর গায়ে একটা রঙিন প্রজাপতিও বসেছে! জাদু জেগে উঠেছে! [SFX: marimba_ding]
**#24 — ডোরা বাঘ (3:18):** সত্যি? প্রজাপতি বসেছে মানেই মিষ্টি আসছে? তাহলে এখন কী করতে হবে? তাড়াতাড়ি বলো!
**#25 — ছোট গোপাল (3:24):** দ্বিতীয় পরীক্ষা! ওই আলপনা আঁকা গোলের ভেতর এক পায়ে দাঁড়িয়ে লাট্টুর মতো ঘুরতে ঘুরতে মজার গান গাইতে হবে!
**#26 — কথক (3:33):** [SFX: flute_trill] যেমন বলা তেমন কাজ! ডোরা বাঘ এক পায়ে দাঁড়িয়ে দুহাত হাঁসের মতো নাড়াতে নাড়াতে ঘুরতে লাগল—একবার, দুবার, দশবার!
**#27 — ডোরা বাঘ (3:42):** [SFX: woodblock_clatter] রসগোল্লা আমার প্রিয়, উড়ন্ত হাঁড়ি দয়া কর! ওরে মা গো! আমার মাথাটা বনবন ঘুরছে! এখানে দুটো চাঁদ আর তিনটে গোপাল কেন?
**#28 — কথক (3:53):** [SFX: mud_splash, trombone_wahwah] ঠিক তখনই রঙিন প্রজাপতিটা বাঘের নাকে বসতেই বড় এক হাঁচি! আর বাঘমামা গিয়ে বসলেন পুকুরপাড়ের ঠান্ডা কাদার গর্তে—মাথায় একটা পদ্মপাতা টুপি!
**#29 — হাবু ছাগল (4:03):** <laugh> হা-হা-হা! বাঘমামাকে এখন একেবারে সবুজ রাজার মতো লাগছে! গলায় শুধু একটা শাপলা ফুল দিলেই হয়! [SFX: goat_bell]
**#30 — ডোরা বাঘ (4:10):** [SFX: dramatic_gong] ব্যস! আর কোনো পরীক্ষা না! আমার কাদার গোসল শেষ! আমি এখনই এই লাল ফিতে টেনে হাঁড়ি খুলব!

### Scene 4 — The Underdog Twist (*উল্টো চাল*) & Rule-of-Three Test 3 (`4:16–5:51`)

`[BGM: heist_comedy]`

**#31 — কথক (4:16):** ওরে বাবা! কাদা মাখা বাঘমামা তো ফিতে ধরেই ফেলেছে! এদিকে গ্রামের মিষ্টির গাড়িটা এখনো সাঁকোর এপারেই আটকে! [SFX: timpani_roll]
**#32 — হাবু ছাগল (4:25):** হায় হায়! এখন হাঁড়িটা খুললে তো আমাদের সব কৌশল ফাঁস হয়ে যাবে রে!
**#33 — ছোট গোপাল (4:32):** [SFX: harp_mystery] ওহো! থামো বাঘমামা! তুমি চিৎকার করলে জাদু ছোট হয়ে যাবে! আর রাগী কথা বললেই সব রসগোল্লা শুকনো নুড়ি হয়ে যাবে!
**#34 — ডোরা বাঘ (4:41):** নুড়ি? আরে বাবা, আমি তো একদম ফিসফিস করে বলছি! আমার গলা বিড়ালের মতো নরম! এখন কী করব গোপাল?
**#35 — ছোট গোপাল (4:49):** শেষ পরীক্ষা! লাল গামছায় চোখ বেঁধে হাঁড়িটাকে খুব আদর করে মিষ্টি কথা বলতে হবে! যত মিষ্টি কথা, তত বেশি রসগোল্লা!
**#36 — কথক (4:58):** [SFX: woodblock_tiptoe] বাঘমামা সঙ্গে সঙ্গে গামছা দিয়ে চোখ বেঁধে নিল। সেই সুযোগে গোপাল আর হাবু পা টিপে টিপে আসল মিষ্টির গাড়িটা সাঁকোর ওপারে পার করে দিল!
**#37 — ছোট গোপাল (5:09):** <short pause> শাবাশ হাবু! আস্তে ঠেল, চাকার আওয়াজ যেন না হয়! বাহ, গাড়ি এখন সাঁকোর ওপারে! [SFX: marimba_ding]
**#38 — ডোরা বাঘ (5:15):** `[SHORTS CLIP START]` ওরে আমার সোনা হাঁড়ি, আমার নরম তুলতুলে মিষ্টি মণি! তাড়াতাড়ি খুলে যাও, আমাকে এক হাজারটা গরম রসগোল্লা দাও! [SFX: portal_whoosh]
**#39 — কথক (5:24):** [SFX: timpani_roll] বন্ধুরা, বলো তো কমেন্টে—ডোরা বাঘ ফিতে খুললে হাঁড়ির ভেতর থেকে কী বেরোবে? মিষ্টি না অন্য কিছু?
**#40 — হাবু ছাগল (5:31):** ওরে, আমি তো ভয়ে চোখ বুজে আছি! বাঘমামা হাঁড়িকে চুমু দিচ্ছে! এবার কী হবে রে গোপাল?
**#41 — ছোট গোপাল (5:38):** তিন, দুই, এক—এবার ফিতে খোলো বাঘমামা!
**#42 — কথক (5:41):** [SFX: party_popper, boing] বাঘমামা চোখ খুলেই ফিতে টানল! অমনি হাঁড়ি থেকে বেরোলো একরাশ হলুদ গাঁদা ফুল, নরম তুলোর বল, আর একটা মজার খেলনা কাগজের স্প্রিং! `[SHORTS CLIP END]`

### Scene 5 — Big Reveal, Comeback & Warm Sharing Ending (`5:51–7:53`)

`[BGM: folk_pop_happy]`

**#43 — ডোরা বাঘ (5:51):** [SFX: slide_whistle_down, duck_honk] কী! এখানে তো একটাও রসগোল্লা নেই! আমার নাকে শুধু একটা গাঁদা ফুল বসেছে! এ তো পুরো খালি হাঁড়ি!
**#44 — ছোট গোপাল (6:00):** <laugh> একদম ঠিক বাঘমামা! এটা উড়ন্ত হাঁড়ি না, তোমার লোভের পরীক্ষা! আর আমাদের গ্রামের মিষ্টির গাড়ি ততক্ষণে নিরাপদে বাড়ি পৌঁছে গেছে!
**#45 — হাবু ছাগল (6:10):** [SFX: xylophone_up] হুররে! গোপালের বুদ্ধিতে আমরা জিতে গেছি! এই দেখো সাইনবোর্ড—খালি হাঁড়ি!
**#46 — ডোরা বাঘ (6:15):** [SFX: bongo_roll] দাঁড়াও! আমার মুকুট কোথায়, আমার ফুলগুলো কোথায়! আরে, আমি তো নিজের লেজ ধরেই ঘুরে যাচ্ছি! <sigh> ধুর, হেরে গেলাম!
**#47 — কথক (6:24):** [SFX: tummy_rumble] ঠিক তখনই বাঘমামার পেট থেকে খিদের গুড়গুড় আওয়াজ এল। বেচারা মুখ নিচু করে নরম ঘাসের ওপর বসে পড়ল।
**#48 — ডোরা বাঘ (6:32):** <sigh> আসলে সকাল থেকে আমি কিচ্ছু খাইনি, গোপাল। তাই লোভ করে সবার মিষ্টি আটকাতে চেয়েছিলাম। আমাকে মাফ করে দাও।
**#49 — ছোট গোপাল (6:41):** মন খারাপ কোরো না বাঘমামা! জোর করে কিছুই মেলে না। এই নাও—বন্ধু হয়ে ভাগ করে খাওয়ার জন্য দুটো আসল গরম রসগোল্লা! [SFX: marimba_ding]
**#50 — হাবু ছাগল (6:51):** আর এই নাও আমার কাছ থেকে একটা মিষ্টি পাকা আম! তবে শর্ত একটাই, আমার ঘাসের ভাগ যেন খেয়ে ফেলো না! [SFX: goat_bell]
**#51 — ডোরা বাঘ (6:59):** <laugh> সত্যি? আমাকে দিলে? আরে বাহ, দারুণ মিষ্টি! আমি আর কখনো কারো রাস্তা আটকাব না, আর হাবুর ঘাসও ছোঁব না!
**#52 — কথক (7:07):** `[BGM: bansuri_outro]` [SFX: sparkle_cascade] সেদিন সন্ধ্যায় লণ্ঠনের আলোয় তিনজন মিলে হাসতে হাসতে মিষ্টি খেল। আজকের গল্পের নৈতিক শিক্ষা হলো—লোভ আর গায়ের জোরে নয়, বুদ্ধি আর ভাগ করে নেওয়ার ভালোবাসাতেই আসল জয়!
**#53 — ছোট গোপাল (7:20):** [SFX: ui_pop_chime] বন্ধুরা, আজকের গল্প কেমন লাগল? লাইক, শেয়ার আর সাবস্ক্রাইব করে বেল আইকন টিপে দাও!
**#54 — হাবু ছাগল (7:27):** [SFX: goat_bell] আর কমেন্টে অবশ্যই লিখো, পরের পর্বে গোপালের কোন নতুন ফন্দি দেখতে চাও!
**#55 — ডোরা বাঘ (7:32):** টাটা বন্ধুরা! ভালো থেকো, আর সবসময় বন্ধুদের সাথে ভাগ করে খেও!
**#56 — কথক (7:37):** [SFX: sparkle_cascade, iris_whoosh] পরের পর্বে আসছে আরও মজার কাণ্ড—পেটুক ভলু ভাল্লুক আর রানি মৌমাছির মধুর ফাঁদ! দেখতে একদম ভুলো না!

---

## Section 4: Clean Copy-Paste Dialogue Blocks by Character

*(Pure spoken Bengali — zero mechanical mouth-SFX, matching Section 3 cue numbers `#01–#56`.)*

### কথক (`bn-BD-NabanitaNeural` | `rate=+4%` | `pitch=+0Hz`)
- **#01:** সকাল থেকেই সোনারপুরের বাঁশের সাঁকোর ওপর বিশাল গণ্ডগোল! গ্রামের সবচেয়ে বড় ডোরা বাঘ রাস্তা আটকে দাঁড়িয়ে আছে।
- **#05:** ছোট্ট গোপাল একহাতে লাল ফিতে বাঁধা ঝকঝকে একটা মাটির হাঁড়ি নিয়ে এগিয়ে এল। হাঁড়ির গায়ে সাদা আলপনা আর মিষ্টি সোনালি আলো!
- **#08:** ডোরা বাঘের চোখ দুটো রসগোল্লার মতো গোল হয়ে গেল! সে তো জিভ বের করে হাঁড়ির দিকে তাকিয়ে আছে।
- **#13:** প্রথম পরীক্ষা শুরু! গোপাল বাঘমামার মাথায় একটা মাটির কলসি বসিয়ে দিল, আর হাবু দৌড়ে একটা খড়ের গাদা টেনে আনল।
- **#16:** এক লাফ, দুই লাফ, আর তিন নম্বর লাফেই বাঘমামা গোল্লায়! কলসিটা মাথায় নাচতে লাগল, আর বাঘমামা সোজা গিয়ে পড়লেন নরম খড়ের গাদার ভেতর!
- **#21:** বাঘমামার চোখ রাগে জ্বলে উঠল! হাবু ভয়ে কাঁপতে কাঁপতে একটা ছোট্ট আমপাতার পেছনে লুকিয়ে পড়ল।
- **#26:** যেমন বলা তেমন কাজ! ডোরা বাঘ এক পায়ে দাঁড়িয়ে দুহাত হাঁসের মতো নাড়াতে নাড়াতে ঘুরতে লাগল—একবার, দুবার, দশবার!
- **#28:** ঠিক তখনই রঙিন প্রজাপতিটা বাঘের নাকে বসতেই বড় এক হাঁচি! আর বাঘমামা গিয়ে বসলেন পুকুরপাড়ের ঠান্ডা কাদার গর্তে—মাথায় একটা পদ্মপাতা টুপি!
- **#31:** ওরে বাবা! কাদা মাখা বাঘমামা তো ফিতে ধরেই ফেলেছে! এদিকে গ্রামের মিষ্টির গাড়িটা এখনো সাঁকোর এপারেই আটকে!
- **#36:** বাঘমামা সঙ্গে সঙ্গে গামছা দিয়ে চোখ বেঁধে নিল। সেই সুযোগে গোপাল আর হাবু পা টিপে টিপে আসল মিষ্টির গাড়িটা সাঁকোর ওপারে পার করে দিল!
- **#39:** বন্ধুরা, বলো তো কমেন্টে—ডোরা বাঘ ফিতে খুললে হাঁড়ির ভেতর থেকে কী বেরোবে? মিষ্টি না অন্য কিছু?
- **#42:** বাঘমামা চোখ খুলেই ফিতে টানল! অমনি হাঁড়ি থেকে বেরোলো একরাশ হলুদ গাঁদা ফুল, নরম তুলোর বল, আর একটা মজার খেলনা কাগজের স্প্রিং!
- **#47:** ঠিক তখনই বাঘমামার পেট থেকে খিদের গুড়গুড় আওয়াজ এল। বেচারা মুখ নিচু করে নরম ঘাসের ওপর বসে পড়ল।
- **#52:** সেদিন সন্ধ্যায় লণ্ঠনের আলোয় তিনজন মিলে হাসতে হাসতে মিষ্টি খেল। আজকের গল্পের নৈতিক শিক্ষা হলো—লোভ আর গায়ের জোরে নয়, বুদ্ধি আর ভাগ করে নেওয়ার ভালোবাসাতেই আসল জয়!
- **#56:** পরের পর্বে আসছে আরও মজার কাণ্ড—পেটুক ভলু ভাল্লুক আর রানি মৌমাছির মধুর ফাঁদ! দেখতে একদম ভুলো না!

### ছোট গোপাল (`bn-IN-TanishaaNeural` | `rate=+8%` | `pitch=+20Hz`)
- **#04:** আরে হাবু, অত কাঁপিস না! মাথা থাকলে সবই সোজা! দেখ তো আমার হাতে কী আছে!
- **#07:** আস্তে আস্তে বাঘমামা! এটা সাধারণ হাঁড়ি না। এটা হলো সোনারপুরের জাদুর উড়ন্ত হাঁড়ি! যা চাইবে, তাই উড়ে বেরিয়ে আসবে!
- **#10:** চুপ থাক হাবু! আজ আর ঝাল মুড়ি না, আজ বাঘমামা নিজেই নাচবেন! শুধু একটু চোখ খুলে মজাটা দেখ!
- **#12:** দেব বাঘমামা, কিন্তু একটা শর্ত! জাদুর হাঁড়ি শুধু রাজকীয় পরীক্ষা পার হলেই খোলে। মাত্র তিনটে সহজ পরীক্ষা!
- **#14:** বাঘমামা, এখন হাঁড়িটা জাদু দেখাবে! তুমি নাকের ওপর এই কলসি রেখে ব্যাঙের মতো তিনবার লাফাও! খবরদার, তোমার সোনার মুকুট যেন নড়ে না যায়!
- **#23:** আরে না না বাঘমামা! হাঁড়ি তো এইমাত্র নড়ে উঠল! দেখো, ওর গায়ে একটা রঙিন প্রজাপতিও বসেছে! জাদু জেগে উঠেছে!
- **#25:** দ্বিতীয় পরীক্ষা! ওই আলপনা আঁকা গোলের ভেতর এক পায়ে দাঁড়িয়ে লাট্টুর মতো ঘুরতে ঘুরতে মজার গান গাইতে হবে!
- **#33:** ওহো! থামো বাঘমামা! তুমি চিৎকার করলে জাদু ছোট হয়ে যাবে! আর রাগী কথা বললেই সব রসগোল্লা শুকনো নুড়ি হয়ে যাবে!
- **#35:** শেষ পরীক্ষা! লাল গামছায় চোখ বেঁধে হাঁড়িটাকে খুব আদর করে মিষ্টি কথা বলতে হবে! যত মিষ্টি কথা, তত বেশি রসগোল্লা!
- **#37:** শাবাশ হাবু! আস্তে ঠেল, চাকার আওয়াজ যেন না হয়! বাহ, গাড়ি এখন সাঁকোর ওপারে!
- **#41:** তিন, দুই, এক—এবার ফিতে খোলো বাঘমামা!
- **#44:** একদম ঠিক বাঘমামা! এটা উড়ন্ত হাঁড়ি না, তোমার লোভের পরীক্ষা! আর আমাদের গ্রামের মিষ্টির গাড়ি ততক্ষণে নিরাপদে বাড়ি পৌঁছে গেছে!
- **#49:** মন খারাপ কোরো না বাঘমামা! জোর করে কিছুই মেলে না। এই নাও—বন্ধু হয়ে ভাগ করে খাওয়ার জন্য দুটো আসল গরম রসগোল্লা!
- **#53:** বন্ধুরা, আজকের গল্প কেমন লাগল? লাইক, শেয়ার আর সাবস্ক্রাইব করে বেল আইকন টিপে দাও!

### ডোরা বাঘ (`bn-IN-BashkarNeural` | `rate=-6%` | `pitch=-18Hz`)
- **#02:** হুঁ! বনের রাজা ডোরার সামনে কেউ টেকে না! এই সাঁকো পার হতে হলে আগে আমার জন্য একশোটা গরম রসগোল্লা আনো!
- **#06:** ওরে বাপরে! ওর ভেতরে কী আছে গোপাল? নিশ্চয়ই হাঁড়ি ভরা ক্ষীর আর রসগোল্লা! আমি তো এক ঢোঁকেই একশোটা খেতে পারি! দাও, সব আমাকে দাও!
- **#11:** কী বললি? এই হাঁড়ি আমার হলে একশোটা কেন, এক হাজারটা রসগোল্লা পাব! এখুনি দাও আমাকে!
- **#15:** ব্যাঙের মতো? হুঁ, বনের রাজার কাছে এটা কোনো ব্যাপারই না! দেখো আমার দারুণ লাফ!
- **#18:** হুঁ! আমি মোটেও পড়িনি! আমি তো খড়ের নরম বিছানায় একটু আরাম করে বিশ্রাম নিচ্ছিলাম!
- **#20:** উফ! খড় ঢুকে গেল নাকে! গোপাল, তুমি কি আমার সাথে মজা করছো? খুলে দেখাও হাঁড়ির ভেতরে কী আছে!
- **#24:** সত্যি? প্রজাপতি বসেছে মানেই মিষ্টি আসছে? তাহলে এখন কী করতে হবে? তাড়াতাড়ি বলো!
- **#27:** রসগোল্লা আমার প্রিয়, উড়ন্ত হাঁড়ি দয়া কর! ওরে মা গো! আমার মাথাটা বনবন ঘুরছে! এখানে দুটো চাঁদ আর তিনটে গোপাল কেন?
- **#30:** ব্যস! আর কোনো পরীক্ষা না! আমার কাদার গোসল শেষ! আমি এখনই এই লাল ফিতে টেনে হাঁড়ি খুলব!
- **#34:** নুড়ি? আরে বাবা, আমি তো একদম ফিসফিস করে বলছি! আমার গলা বিড়ালের মতো নরম! এখন কী করব গোপাল?
- **#38:** ওরে আমার সোনা হাঁড়ি, আমার নরম তুলতুলে মিষ্টি মণি! তাড়াতাড়ি খুলে যাও, আমাকে এক হাজারটা গরম রসগোল্লা দাও!
- **#43:** কী! এখানে তো একটাও রসগোল্লা নেই! আমার নাকে শুধু একটা গাঁদা ফুল বসেছে! এ তো পুরো খালি হাঁড়ি!
- **#46:** দাঁড়াও! আমার মুকুট কোথায়, আমার ফুলগুলো কোথায়! আরে, আমি তো নিজের লেজ ধরেই ঘুরে যাচ্ছি! ধুর, হেরে গেলাম!
- **#48:** আসলে সকাল থেকে আমি কিচ্ছু খাইনি, গোপাল। তাই লোভ করে সবার মিষ্টি আটকাতে চেয়েছিলাম। আমাকে মাফ করে দাও।
- **#51:** সত্যি? আমাকে দিলে? আরে বাহ, দারুণ মিষ্টি! আমি আর কখনো কারো রাস্তা আটকাব না, আর হাবুর ঘাসও ছোঁব না!
- **#55:** টাটা বন্ধুরা! ভালো থেকো, আর সবসময় বন্ধুদের সাথে ভাগ করে খেও!

### হাবু ছাগল (`bn-BD-PradeepNeural` | `rate=+10%` | `pitch=+16Hz`)
- **#03:** ওরে বাবা রে! ম্যাঁ-ম্যাঁ-ম্যাঁ! গোপাল রে, আমাদের তো আজ মিষ্টি শেষ! এখন আমরা কীভাবে ফিরব রে?
- **#09:** আরে গোপাল! গত সপ্তাহে যেমন টুনটুনি আর শিয়ালের ঝাল মুড়ির কাণ্ডে আমাদের কান দিয়ে ধোঁয়া বেরিয়েছিল, আজ আবার কী নতুন ফন্দি করছিস?
- **#17:** ওরে বাপরে! বাঘমামাকে তো পুরো হলুদ খড়ের পাহাড় লাগছে! খড়ের ভেতর থেকে শুধু লেজটা নড়ছে!
- **#19:** বন্ধুরা! বাঘমামার খড়ে পড়া দেখে মজা পেলে তাড়াতাড়ি লাইক করে দাও! আর কমেন্টে লেখো, বাঘমামা প্রথম পরীক্ষায় পাশ না ফেল?
- **#22:** ম্যাঁ-ম্যাঁ-ম্যাঁ! গোপাল, বাঘমামার রাগ দেখে আমার শিং দুটোও কাঁপছে! এবার বোধহয় পালাতে হবে রে!
- **#29:** হা-হা-হা! বাঘমামাকে এখন একেবারে সবুজ রাজার মতো লাগছে! গলায় শুধু একটা শাপলা ফুল দিলেই হয়!
- **#32:** হায় হায়! এখন হাঁড়িটা খুললে তো আমাদের সব কৌশল ফাঁস হয়ে যাবে রে!
- **#40:** ওরে, আমি তো ভয়ে চোখ বুজে আছি! বাঘমামা হাঁড়িকে চুমু দিচ্ছে! এবার কী হবে রে গোপাল?
- **#45:** হুররে! গোপালের বুদ্ধিতে আমরা জিতে গেছি! এই দেখো সাইনবোর্ড—খালি হাঁড়ি!
- **#50:** আর এই নাও আমার কাছ থেকে একটা মিষ্টি পাকা আম! তবে শর্ত একটাই, আমার ঘাসের ভাগ যেন খেয়ে ফেলো না!
- **#54:** আর কমেন্টে অবশ্যই লিখো, পরের পর্বে গোপালের কোন নতুন ফন্দি দেখতে চাও!

---

## Section 5: YouTube Packaging (Metadata, SEO & Pinned Comment)

### 5.1 Short Mobile-First Titles (`<55 chars`, no `Ep 1` prefix)
1. **Primary:** `গোপাল vs চতুর বাঘ: উড়ন্ত হাঁড়ি! 🍯` *(35 chars)*
2. **Alt A:** `বাঘমামার ৩ পরীক্ষা! গোপালের উড়ন্ত হাঁড়ি 😂` *(43 chars)*
3. **Alt B:** `লোভী বাঘ vs ছোট গোপাল: খালি হাঁড়ির জাদু! 🍯` *(43 chars)*

### 5.2 Kid-Friendly Video Description
```text
সোনারপুরের বাঁশের সাঁকো আটকে দাঁড়িয়েছে পেটুক ডোরা বাঘ! একশোটা রসগোল্লা না পেলে সে কাউকে পার হতে দেবে না! 😱
কিন্তু আমাদের বুদ্ধিমান ছোট গোপালের কাছে আছে এক অদ্ভুত "জাদুর উড়ন্ত হাঁড়ি"! দেখুন তো গোপালের ৩টি মজার রাজকীয় পরীক্ষায় বাঘমামা কীভাবে খড়ের গাদা আর কাদার গর্তে পড়ে! 😂

✨ আজকের নৈতিক শিক্ষা: লোভ আর গায়ের জোরে নয়, বুদ্ধি আর ভাগ করে নেওয়ার ভালোবাসাতেই আসল জয়!

⏱️ Chapters:
0:00 উড়ন্ত হাঁড়ির শুরু
1:05 জাদুর হাঁড়ির ঘোষণা
1:47 প্রথম পরীক্ষা: ব্যাঙের লাফ!
2:47 দ্বিতীয় পরীক্ষা: এক পায়ে ঘূর্ণি!
4:16 গোপালের উল্টো চাল
5:15 শেষ পরীক্ষা ও আসল চমক!
7:07 নৈতিক শিক্ষা ও পরের পর্বের টিজার

👉 পরের পর্বে আসছে: পেটুক ভলু ভাল্লুক vs রানি মৌমাছি! মধুর ফাঁদ দেখতে সাবস্ক্রাইব করে রাখো!
```

### 5.3 Ready-to-Paste Bengali Pinned Comment
> বন্ধুরা, আজকের গল্পে ডোরা বাঘের কোন পরীক্ষাটা তোমাদের সবচেয়ে মজার লেগেছে? **১) ব্যাঙের লাফ**, **২) এক পায়ে ঘূর্ণি**, নাকি **৩) চোখ বেঁধে হাঁড়িকে মিষ্টি কথা বলা**? আর বলো তো, **১ বা ২ বা ৩**—কোনটা সেরা? কমেন্টে লিখে জানাও! 🍯😂👇

### 5.4 Tags (Bangla + Banglish) & Hashtags
- **Tags:** `bangla cartoon, bengali moral story, gopal bhar style story, chhoto gopal, dora bagh, bangla kids cartoon, bangla golpo, chotoder golpo, bangla rupkotha, moral stories in bengali, funny bengali cartoon, গোপাল ভার, বাংলা কার্টুন, ছোটদের গল্প, বাঘ আর গোপাল, মজার গল্প, নৈতিক শিক্ষা`
- **Hashtags:** `#BanglaCartoon #BengaliMoralStory #ChhotoGopal #BanglaGolpo #KidsCartoon`

---

## Quality Audit Pass (Ages 5–10 Kid-Viewer Gate)

> *Verified programmatically via Python against Section 3, Section 4, Section 5, and `script_cues.json`.*

- **Word Count & Pacing:** **986 exact spoken Bengali words** across **56 cues (`#01–#56`)** — `7.58 min` spoken @ 130 wpm (`7:53` total with 4.0s Title Card + 8.0s End-Screen), squarely inside the **960–1,020 word (7–8 min)** target! Instant hook at `0:04`, plan launch at `0:56`, zero narrator pauses in the first 90s (`0:00–1:30`), and playful Rule-of-Three escalation (`খড়ের গাদা` → `কাদার গর্তে পদ্মপাতা টুপি` → `চোখ বেঁধে মিষ্টি কথা`).
- **Speaker Balance:** কথক `293` words (15 cues), ডোরা বাঘ `276` words (16 cues), ছোট গোপাল `244` words (14 cues), হাবু ছাগল `173` words (11 cues) — lively back-and-forth cartoon rhythm.
- **Retention & Engagement:** 1 Series Callback Gag (`#09` *টুনটুনি আর শিয়ালের ঝাল মুড়ি*), 1 fast non-stopping micro-CTA (`#19` at `2:38`), 2 organic mid-video Comment Quizzes (`#19` & `#39`), 1 marked **36-second** Shorts clip (`#38–#42`, `5:15–5:51`), warm sharing ending (`#47–#51`), moral lesson (`#52`), in-character outro (`#53–#55`), and 8s Next-Episode Teaser (`#56` *ভলু ভাল্লুক আর রানি মৌমাছির মধুর ফাঁদ*).
- **Audio & Kid-Safe Craft:** 100% kid-safe slapstick, 4 locked `edge-tts` Bengali neural voices unchanged, **0 mouth-made mechanical SFX** inside spoken lines (all SFX routed to `sfx_library/` keys), all 3 YouTube titles verified `<55` chars (`35`, `43`, `43`).
- **Machine-Readable Export:** Clean JSON cue list exported to `/home/antigravity/artifacts/file_generation/ttl=63d/intermediate/ep02_gopal_vs_bagh/script_cues.json` with exact `sfx`, `bgm`, `scene`, `shot`, `emotion`, and optional `act_tag` fields matching `audio_director.py`.

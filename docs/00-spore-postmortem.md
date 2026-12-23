# 00 — What Spore Got Right & Wrong

Before designing a spiritual successor, it helps to be crystal clear about two things:

1. **What made *Spore* magical** (never lose these — they are the soul of the game).
2. **Where *Spore* stumbled** (so we fix the root causes, not just the symptoms).

This breakdown focuses on the parts of the game we care most about: **the Creators**, **Cell & Creature**, and **Tribal & Civilization**.

---

## Part 1: What Spore Nailed (Keep This Soul)

### 1. Instant, joyful creation with zero modeling skill
Spore's Creature Creator is still one of the greatest toys ever shipped in a video game. Dragging a spine, snapping on limbs, twisting joints, painting patterns, and immediately seeing your goofy monster walk, blink, and sneeze in the test drive felt like magic. Procedural animation (the game figuring out how to animate *whatever* shape you made) turned every player into an artist.

### 2. Emotional attachment to *your* species
Because *you* sculpted their eyes, picked their colors, dressed them in tribal hats, and designed their huts and cars, you cared about them in a way pre-made game units never trigger. Even a silly, lopsided creature felt like "my little guy."

### 3. The feeling of scale and growing up
Zooming out from a microscopic tide pool, crawling onto a beach for the first time, lighting your first campfire, and eventually seeing a whole city built in your species' style is an unforgettable emotional arc.

### 4. Accessible, playful tone
Spore wasn't a dry biology textbook or a punishing hardcore simulator. It was charming, expressive, funny, and welcoming to experiment in — whether you wanted to build a majestic dragon or a six-legged potato with googly eyes.

---

## Part 2: What Spore Got Wrong (And How to Do Better)

### Flaw 1: "Stat-stick" creatures — form didn't match function, *and* optimization punished creativity
- **What happened in Spore:** Parts were mostly numbered stat upgrades (e.g., *Bite Lv 5*, *Sing Lv 5*). Whether a mouth was on your face or your butt, or whether you slapped six identical hands onto your torso, the game mostly summed up the biggest stat numbers. Worse: if you wanted to win, you had to cover your cute creature in ugly late-game "optimal" parts.
- **The root tension:** Two extremes both fail:
  - *Pure stats* → ugly min-maxed monsters; body shape doesn't matter.
  - *Hardcore physics sim* → cute/weird creatures fall over and can't walk, killing the fun.
- **How we fix it:** **Decouple looks from power *and* make shape matter gently.**
  - Let any part scale up with evolution (so a cute starter mouth or fluffy tail stays viable all game via traits/upgrades — like a built-in cosmetic/tier separation).
  - Make *anatomy* matter in fun, readable ways: long legs = faster stride, wings = gliding/leaping, wide stance = harder to knock over, tall neck = spot danger and reach high fruit — while a forgiving procedural animator still lets weird creatures move happily.

### Flaw 2: "Five shallow minigames in a trench coat"
- **What happened in Spore:** Each stage was basically a different genre from a different era of gaming — *Pac-Man/flOw* (Cell) → *World of Warcraft* hotbar (Creature) → *Warcraft* lite (Tribal) → *Civilization/RTS* lite (Civ) — and each stage threw away almost everything from the one before it.
- **Why it hurt:** You spent an hour evolving a stealthy gliding herbivore, and the second you hit Tribal Stage, none of that mattered except one passive bonus ability. Your creatures became generic little RTS workers.
- **How we fix it:** **Evolution echoes forward (Continuity).**
  - Don't erase your species when a stage changes — *layer* new mechanics on top of who they already are.
  - A nocturnal, climbing species builds tree-canopy villages and hunts at dusk. A burrowing herbivore farms underground roots and builds domed earth cities. A social songbird species uses acoustics and festivals in diplomacy.
  - Even better: let transitions feel like **natural milestones in the same living world**, not a loading screen into a totally different game.

### Flaw 3: Repetitive, button-mashing core loops
- **What happened in Spore:**
  - *Creature Stage* boiled down to walking to a nest and pressing `1-2-3-4` on cooldown (either Bite/Charge/Strike/Spit or Sing/Dance/Charm/Pose) over and over until a bar filled up.
  - *Tribal Stage* was a tiny loop of gathering food, gifting baskets or raiding 5 neighboring huts, with very little strategy or personality.
  - *Civilization Stage* was a rushed real-time map rush with weak AI, copy-pasted spice geysers, and shallow 3-flavor cities (Military / Religious / Economic).
- **How we fix it:** **Fewer, richer interactions with real curiosity and emergent stories.**
  - In **Creature Stage**, interacting with other species should feel like living in an ecosystem: watching how another species behaves, sharing food, warning of predators, mimicking calls, defending territory, raising young, surviving weather/seasons.
  - In **Tribal Stage**, focus on *culture, tools, and domestication*: taming wild creatures you met in Creature Stage, inventing music/art/fire/shelter, trading or clashing with rival tribes that have distinct personalities.
  - In **Civilization Stage**, focus on *living cities and meaningful world politics*: trade routes, cultural influence, ecology vs. industry (your planet still has the wild creatures from earlier!), wonders, and vehicles/buildings whose designs feel expressive and alive.

### Flaw 4: Over-scoping with the Space Stage starved the planet
- **What happened in Spore:** EA/Maxis tried to build the entire universe — including a sprawling, repetitive Space Stage — which drained engineering and design time from the earlier stages (and famously forced them to cut the Aquatic Stage and deepen none of the mid-stages).
- **Our biggest advantage:** We are **not** building a Space Stage. Focusing purely on the **Planetary Arc (Cell → Creature → Tribe → Civilization)** cuts the scope in half *and* lets the planet itself become a rich, memorable character from beginning to end.

### Flaw 5: Lifeless worlds between points of interest
- **What happened in Spore:** Outside of fixed creature nests, the planet was mostly empty painted terrain. Other creatures didn't really hunt each other, migrate, sleep, or form food webs.
- **How we fix it:** **A smaller, hand-tuned or biome-rich living world** beats a giant empty planet. Even a modest island/continent with distinct biomes (tide pools, lush forest, canyons, snowy peaks), day/night cycles, food chains, and migrating herds feels 10× more alive than an empty sphere.

### Flaw 6: Creators felt optional or purely cosmetic in later stages
- **What happened in Spore:** Creature Creator got tons of love, while the Outfit, Building, and Vehicle Creators had fewer gameplay hooks — especially buildings, which were mostly decorative blocks snapped onto fixed slots.
- **How we fix it:** Give **every Creator** a moment to shine and feel rewarded:
  - **Creatures** visibly interact with the world (eating, grooming, dancing, carrying items with their actual hands/mouths).
  - **Outfits** reflect tribal roles (gatherer, musician, scout, elder) and cultural flair.
  - **Buildings** visibly bustle with your creatures going in and out, reacting to weather, and expressing your city's identity (cozy, grand, industrial, nature-woven).
  - **Vehicles** feel playful and distinctive on land, sea, and air, with designs that visibly match their role.

---

## Summary Table: Spore vs. Firehawk Evolution

| Area | Spore (2008) | Our Goal |
| --- | --- | --- |
| **Scope** | Cell → Space (spread too thin) | **Cell → Civilization** on one rich, living planet |
| **Creature stats vs. looks** | Ugly part-stacking beats cute design | **Aesthetics stay viable**; anatomy adds fun flavor & capabilities |
| **Stage transitions** | Hard resets into unrelated minigames | **Traits & biology echo forward** into Tribe & Civilization |
| **Creature gameplay** | Cooldown button clicking at nests | **Living ecosystem**: curiosity, survival, social bonding, raising young |
| **Tribe & Civ gameplay** | Shallow mini-RTS rush | **Culture, domestication, cozy-to-grand city building & diplomacy** |
| **Creators** | Amazing Creature Creator; thinner later ones | **Joyful Creators throughout** (creatures, outfits, buildings, vehicles) |

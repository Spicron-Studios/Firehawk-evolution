# 01 — Core Concept & Design Pillars

> **Working Title:** Firehawk Evolution
> **Target Audience (Audience of One First!):** A player who adores *Spore*'s Creators and the journey through Cell, Creature, Tribal, and Civilization stages — who wants a deeper, warmer, more cohesive version of that fantasy without the Space Stage bloat.

---

## High-Concept Pitch

**Sculpt a species from scratch, live as them in a breathing ecosystem, guide their first campfires and tamed companions, and watch their unique biology blossom into a civilization of your own design.**

---

## The 5 Design Pillars

In game design, **pillars** are the 4–5 rules you check every idea against. If a feature breaks a pillar, cut or rethink it.

1. **Creation Is Play, Not Paperwork**
   The Creators (creature, outfit, building, vehicle) should be toys in their own right — intuitive, tactile, expressive, and instantly rewarding to test and watch come alive. Never force a player to make their creation ugly just to get better stats.

2. **One Living Planet, Not Five Disconnected Minigames**
   Every stage takes place on the *same* evolving world. The reefs where you swam as a cell become the coasts your creatures explore, the forests your tribe settles, and the bays where your civilization's ships sail.

3. **Biology Shapes Culture**
   What you evolve *matters later*. Diet, locomotion, senses, and temperament don't vanish when you invent fire — they unlock unique tribal traditions, domesticated pets, architectural quirks, and civilization playstyles.

4. **Multiple Joyful Ways to Thrive**
   Friendly/social, curious/scientific, defensive/harmonious, or fierce/territorial should *all* feel deep and fun — not just "click the red button vs. click the green button."

5. **Small & Deep Beats Huge & Empty**
   A tight, expressive world with memorable neighboring species, distinct biomes, and charming animation beats procedural infinity every time.

---

## The Four-Stage Planetary Arc

### Stage 1 — Cell (The Tide Pool)
- **Fantasy:** Tiny, vibrant, immediate fun — the warm-up that introduces how your species eats, moves, and reacts.
- **Core Loop:** Swim through layered tide-pool depths (sunlit shallows to murky vents), eat, dodge/outsmart bigger cells, discover simple evolutionary traits (diet, locomotion, senses, defenses), and mate to evolve.
- **Carryover to Creature:** Sets your starting diet (herbivore / carnivore / omnivore / filter-feeder), baseline temperament, and first body-plan hint (fins, cilia, shell, tendrils).

### Stage 2 — Creature (The Wild World)
- **Fantasy:** *Being* your creature in a lush, lively ecosystem — exploring, growing up, making friends (or rivals), and carving out your niche.
- **Core Loop:** Explore distinct biomes, forage or hunt, interact with other species through expressive behaviors (curiosity, play, gifts, mimicry, warnings, or territorial battles), raise offspring, and unlock evolutionary adaptations through what you actually *do* (swimming a lot unlocks aquatic adaptations; climbing unlocks grip/gliding; socializing unlocks expressive voices/plumes).
- **Creator Role:** Full **Creature Creator** — spine, limbs, mouths, eyes, patterns, voices, and personality animations.
- **Carryover to Tribe:** Your species' physical traits (speed, climbing, swimming, night vision, pack size, social vs. solitary) and relationships with neighboring species (some remember you as friends — ready to be tamed later!).

### Stage 3 — Tribe (The First Campfire)
- **Fantasy:** Moving from wild animal to clever community — tools, music, taming wild beasts, dressing your creatures, and meeting rival tribes.
- **Core Loop:** Grow a cozy village, assign roles (gatherers, hunters, crafters, musicians, scouts), tame wild creatures from Stage 2 as companions/mounts/livestock, invent early culture (fire, instruments, art, shelter), and choose how to relate to neighboring tribes (trade, festivals, alliances, or raids).
- **Creator Role:** **Outfit & Tool Creator** (hats, cloaks, masks, charms, instruments, tribal totems) + customizable **Tribal Huts**.
- **Carryover to Civilization:** Your tribe's cultural identity (e.g., Harmonious, Artisanal, Mercantile, Martial, Nature-Bonded), domesticated species, and village layout anchor your capital city.

### Stage 4 — Civilization (A Planet Made by You)
- **Fantasy:** Guiding your species' cities across the whole planet — designing iconic architecture and vehicles, balancing nature and progress, and uniting the world in your own style.
- **Core Loop:** Build and customize cities across biomes, design land/sea/air vehicles, establish trade, culture, diplomacy, or defense with rival nations of your own species (and maybe even uplift or protect wild ecosystems!), and reach a world-uniting victory (Cultural Wonder, Trade Federation, Ecological Harmony, or Conquest).
- **Creator Role:** **Building Creator** (City Hall, Homes, Factories, Cultural/Entertainment hubs) and **Vehicle Creator** (Land, Sea, Air).
- **Endgame Sandbox:** Instead of abruptly shooting into an empty galaxy, winning lets you keep playing in a **Living Planet Sandbox** — remixing creatures, decorating cities, running festivals, or watching your biosphere evolve.

---

## The Smart Way to Actually Build This (Vertical Slice Strategy)

A huge mistake first-time game projects make is trying to build all 4 stages at once (and burning out before anything is playable).

Instead, we can design the whole vision on paper **first**, then build in **playable milestones** — where every milestone is genuinely fun for your wife to play on its own:

1. **Milestone 0 — Game Design Bible (Now):** Lock in the feel, tone, visual style, core loops, and technical stack.
2. **Milestone 1 — The Creature Toybox (Vertical Slice):** A standalone, super-fun Creature Creator + small test playground where you can sculpt a creature, paint it, and watch it walk, emote, eat, and play. *(If this isn't pure joy, nothing else matters!)*
3. **Milestone 2 — Creature Stage Mini-Ecosystem:** One lush biome with 4–5 AI species, food web, social/predator interactions, and evolving traits.
4. **Milestone 3 — Cell Stage Prologue:** Quick, juicy tide-pool origin that flows seamlessly into Creature Stage.
5. **Milestone 4 — Tribe Stage:** Growing your nest into a village, outfits, taming, and rival tribes.
6. **Milestone 5 — Civilization Stage:** Cities, buildings, vehicles, and uniting the planet.

---

## Open Design Decisions (What We Should Decide Next)

1. **Tone & Visual Style:**
   - Cozy stylized 3D (like *Spore* / *Slime Rancher* / *Animal Crossing* — colorful, expressive, approachable)?
   - Stylized 2.5D / diorama look (easier to build solo/small-team while still feeling tactile and charming)?
   - More grounded/naturalistic (*Thrive* / *Niche* / *Ancestors*)?
2. **Difficulty & Vibe:**
   - Mostly **cozy & creative** (low stress, forgiving, focus on discovery and self-expression)?
   - **Balanced** (real survival tension and strategy, with difficulty sliders)?
   - **Deep strategy/sim** (challenging ecology and civilization management)?
3. **Where does she spend the *most* time in Spore?**
   - Does she spend hours tweaking creatures/buildings, or rushing through stages to watch the story unfold, or replaying Creature/Tribal/Civ with different playstyles (e.g., friendly vs. fierce)?
4. **Platform & Engine Direction** *(once the design feels right)*:
   - Desktop app (Godot, Unity, Unreal) vs. Web/cross-platform? (Godot is free, lightweight, great for stylized 3D/2.5D, and friendly for indie projects.)

<div style="text-align: center; font-size: 6rem; line-height: 4rem; margin-top: 2.5rem;">STRIVE</div>
<div style="text-align: center; font-size: 4rem">Psionics Module</div>
<div style="text-align: center; font-size: 1rem">Version 1 (Playtest)</div>

# Introduction
This is the Module containing the rules enabling play in a medieval fantasy game world, which includes supernatural monsters and magic. Only the differences and additions to the core rules are included in this document. 

This Module is best suited for a medium fantasy setting. It introduces magic, which is a **powerful** tool, that comes with significant, but manageable risk. 

The Module introduces:
* The [Arcana](#arcana-arc) Attribute.
* [Magic](#magic) rules.
* Medieval/fantasy themed [Armors](#armor), [Shields](#shield-types), [General Assets](#general-assets), [Weapons](#weapon-families) and [Skills](#lists-of-skills).

# Table of Contents
- [Introduction](#introduction)
- [Table of Contents](#table-of-contents)
- [Glossary](#glossary)
- [The Veil](#the-veil)
- [Psionics (Wit/Wit)](#psionics-witwit)
- [Creature Compendium](#creature-compendium)
  - [Veil Entities](#veil-entities)
    - [The Monolith](#the-monolith)
    - [Perfection](#perfection)
    - [The Tar Mycelium](#the-tar-mycelium)
    - [Cacophony of Flesh](#cacophony-of-flesh)
    - [The Puppeteer](#the-puppeteer)

# Glossary

| Term                                                        | Meaning / Description  |
| ----------------------------------------------------------- | ---------------------- |
| [OPN](#psionics-arcwit)                                     | Openness to [The Veil](#the-veil). |
| [The Veil](#the-veil)                                       | The place that transcends this, or any, universe. The path to true enlightenment and absolute madness. |

# The Veil
Whenever a psion uses their ability, they mentally reach out to the forces *beyond* The Veil, which causes **Veil Degradation**. When Veil Degradation becomes too great, strange and horrible things ensue. 

The limits for Veil Degradation are `0` and `100`. Unlike mages, who manage only their own resource, Veil Degradation is shared by **all** Characters in the current scene and follows the psion wherever they go. It automatically lowers by `10` every QoD or resets to `0` when The Veil *shatters*. 

Whenever the psion uses their ability and Veil Degradation is above `0`, roll a percentile die (`2D10`, of which one is the "tenth" die and one is the "singles" die). If the result is above the current Veil Degradation, nothing happens. You were fortunate! But if it was below or equal to the current Veil Degradation, The Veil is lifted, momentarily. When that happens, one of the following effects ensue, based on the current Veil Degradation. Afterwards, Veil Degradation is lowered by `20`. However, if Veil Degradation reaches `100+`, the Veil *shatters*, causing it to reset to `0` and always results in a **Veil Entity** following the psion into their world.

As The Veil degrades, the very air begins to hum and buzz. There are voices on the wind, spoken in unfamiliar tongue and too subtle to hear. The light twists and occasionally shows visions from The Beyond, but too alien to comprehend. 

| Veil Degradation | Effect                              | 
| ---------------- | ----------------------------------- |
| 0-10             | Foreign doubts gnaw at the mind. All psions in the scene suffer `-1D` for their next Test. |
| 11-20            | All psions in the scene are overcome with terror and rendered [Terrified](./strive-core.md#terrified). |
| 21-30            | Every creature in the scene is force moved in a random direction by `5` Fields. |
| 31-40            | All psions in the scene suffer `+3` [Arcane Slag](#arcane-overheat--slag)! |
| 41-50            | Every creature in the scene suffers a random [Illness](strive-core.md#illness). |
| 51-60            | Every creature in the scene suffers `+1` [Bleeding](strive-core.md#bleeding). |
| 61-70            | All Characters in the scene suffer `+3` [Arcane Slag](#arcane-overheat--slag)! |
| 71-80            | Time reverses momentarily. The current Round's initiative order reverses. Or outside combat, the last few minutes play back in reverse. |
| 81-90            | The flesh is malleable. All creatures in the scene suffer a random mutation. Or they could resist the transformation, and instead suffer `20` [Pure](strive-core.md#damage-types) Damage and `+2` [Bleeding](strive-core.md#bleeding)! |
| 91-100           | A *thing* from beyond The Veil is pulled through to your world. As a GM, see [Veil Entities](./strive-fantasy-game-masters-resource.md#veil-entities). |

# Psionics (Wit/Wit)
A psionic awareness grants access to supernatural abilities beyond those of mere magics. See also [The Veil](#the-veil). 

The psion may choose how much they wish to open up to The Veil. This is represented by their Openness, abbreviated as **OPN**. The OPN they choose may be at most their Level in Psionics. 

* Obvious: The psion's eyes glow with the inscrutable light of the stars, when they use their psionic abilities.
* Prerequisites:
  * Wit `5+` and Arcana `5+` OR innate.
  * An event that causes a psychic awakening. Consult your GM. 

| Level | Name                 | AP | Distance | Ob                              | Veil Degradation | Effect(s)                      |
| ----- | -------------------- | -- | -------- | ------------------------------- | ---------------- | ------------------------------ |
| 0     | Emotional Connection | 1  | OPN * 10 | Opposed by Self-Control - OPN   | OPN * 2          | Read and/or alter another creature's emotional state. |
| 0     | Telekinesis          | 2  | OPN * 5  | Opposed by Self-Control - OPN   | OPN * 2          | Force move a ST by `OPN * 2`. |
| 0     | Telepathy            | 1  | OPN * 15 | OPN                             | OPN * 2          | **Concentration (1)**: Communicate wordlessly with `OPN` targets. Language barriers do not apply to this form of communication. |
| 1     | Repulse              | 1  | 20       | OPN                             | OPN * 3          | **Reaction**: Upon having been Attacked successfully, repulse your Attacker psionically. They are force moved backwards by `OPN * 2`. |
| 1     | Levitate             | 1  | OPN * 6  | OPN                             | OPN * 3          | **Concentration (3)**: Cause yourself or one other ST of choice, within *distance* to levitate up to `OPN * 6` Fields above the ground. |
| 1     | "Vanish"             | 1  | OPN * 6  | OPN                             | OPN * 4          | **Concentration (3)**: Cause up to `OPN` targets of choice, within *distance* to become *unperceivable* to `OPN` other targets of choice, within distance. |
| 3     | Veil Hop             | 3  | OPN * 3  | OPN                             | OPN * 5          | Cause a dimensional rift to open and swallow a ST of choice, which another rift releases at a location of your choosing, a moment later. |
| 3     | Join The Veil        | 2  | OPN * 3  | Opposed by Self-Control - OPN   | OPN * 3          | Shroud a ST in the inscrutable darkness of The Beyond. They become [Terrified](strive-core.md#terrified) of the psion and [Marked](./strive-core.md#marked). |
| 4     | Try Again            | 1  |          |                                 | 25               | **Reaction**: When you or someone else resolves a Test, create a minute overlap of timelines, and displace a snippet of your own timeline with a hopefully better one. You or they must now repeat the Test. The new result is final. This can only be attempted once for a given Test. |

**Rituals**

| Level | Name                 | Preparation | Ritualists | Phases / Duration      | Veil Degradation | Effect(s)                      |
| ----- | -------------------- | ----------- | ---------- | ---------------------- | ---------------- | ------------------------------ |
| 4     | Memory Re-write      | Elaborate   | `1`        | `1` / `1` Hour         | OPN * 3          | Re-write the memory of a ST, up to `OPN * 3` Fields away. Make them forget, or implant in them a memory they never had. |

# Creature Compendium
A by no means exhaustive list of Veil-themed entities for the GM to draw from. 

In the Characteristics blocks below, when armor is concerned, it may be noted in the form `U/F/S`, which are simply the pre-calculated values the armor provides under consideration of the degrees of [Flanking](./strive-core.md#flanking). The order is always: Unthreatened, Flanked and Surrounded. However, armor may also be noted as a plain value, e. g. `5`, which implies the creature does not suffer [Flanking](./strive-core.md#flanking) and enjoys a flat resistance. Inversely, a negative number implies a particular weakness. E.g. `-5 Freezing` implies a creatures always takes an additional `5` points of Freezing Damage whenever it suffers any amount of Freezing Damage, **before** armor and resistances are applied. 

## Veil Entities
Veil Entities are unlike any other. They are strange and unfathomable things from a dimension, or other form of existence unlike any we know. These entities aren't necessarily evil, nor are they particularly interested in causing harm, if indeed they are capable of sapience at all. It is their very nature that is harmful to ours. Fortunately, The Veil reclaims its denizens diligently. 

### The Monolith
A rough-hewn, crystalline monolith of obsidian color. Crimson veins pulsate gently, just beneath the surface. It draws every gaze towards it, whispering unknowable secrets and beckoning with malignity. Everyone within a `30` Field AoE radius around it is affected and suffers `+1` [Bleeding](strive-core.md#bleeding) at the start of their Turn and **cannot** look away, for as long as they have line of sight to it. The Monolith lasts for `5` Rounds or `5` minutes, before The Veil reclaims it. When that happens, it explodes, dealing `8` [Bludgeoning](strive-core.md#damage-types) Damage and inflicting `+2` [Bleeding](strive-core.md#bleeding) to all within its radius.

* **Tags**: Veil-Entity

### Perfection
A giant sphere of pure white light. Its surface is infinitely smooth. Nothing can stick to it, nothing can touch it. Everything that touches it, is thrown back, by `8`. And yet, every living thing in a `30` Field AoE radius around it desires nothing more than to touch it, unless they succeed a Self-Control Test at Ob `4` at the start of their Turn. The Sphere lasts for `5` Rounds or `5` minutes, before it vanishes, leaving behind darkness and emptiness that fills all hearts with unconsolable sorrow. Every creature in range is [Pacified](strive-core.md#pacified) for `1` Round or minute.

### The Tar Mycelium
The entire scene is covered in a black, slimy web of tiny pulsating strands of a massive mycelium. This fungus grows quickly, rapidly enveloping everything it touches. The entire scene is considered Difficult Terrain. If a creature stands still for `2` Turns, the fungus envelops them and begins devouring them alive. They suffer `1D4` [Acid](strive-core.md#damage-types) Damage at the end of their second Turn and after that, at the start of every Turn they haven't yet moved.

The mycelium dissipates into black smoke after `3` Rounds. 

* **Tags**: Veil-Entity, myconid

### Cacophony of Flesh
An abominable mound of misshapen flesh, with countless ragged tentacles of various sizes protruding from it. As soon as it is able, it will violently thrash about, trying *desperately* to inflict vengeful violence upon all in its path. Lasts for `5` Rounds or `5` minutes, before it melts away gruesomely. 

* **Power**: Regular, CR: `20`
* **Roles**: Tank, Brawler
  * This aberration is not your average foe. It is not to be engaged, as trying to slay it would be far too perilous.
* **Behavior**: 
  * Hungrily seeks and lurches towards victims to devour. 
* **Tags**: Veil-Entity

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 5     | 5     | 10    | 10    | 1     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 4      | 1      | 5      | 200 | 5          | 1      |                   |

**Traits**:
* [Climber + Sticky](strive-core.md#climber--2-points-2-cr)

**Skills**: 
* **Unarmed Combat**: Level `5`, Innate
* **Slam (Str/Tough)**:
  * Slam down with your entire body, enveloping all within reach in a tentacled mass. They are rendered [Prone](./strive-core.md#prone) and [Grappled](./strive-core.md#grappled).
  * Level: `4`, AP: `2`, Ob: `4`, Ranged: `2`, AoE (radius): `2` Fields
  * `≤ 1`: `8` Bludgeoning
  * `= 2`: `10` Bludgeoning
  * `≥ 3`: `12` Bludgeoning
* **Thrash (Agi/Str)**:
  * Everything in a `3` radius around you is thrown away from you as your tentacles flail about, wildly.
  * Level: `4`, AP: `3`, Ob: `4`, Ranged: `2`, AoE (radius): `2` Fields
  * `≤ 1`: Force-move `2`
  * `= 2`: Force-move `4`
  * `≥ 3`: Force-move `6`
* **Devour (Agi/Str)**:
  * Devour a ST creature in one swoop. As they enter your stomach, they are considered [Grappled](./strive-core.md#grappled) and cannot move on their own. They suffer `6` Acid Damage at the start of your every Turn. Only one creature may be devoured, at a time. You can spit out a creature you devoured, at no AP cost.
  * Level: `3` AP: `2`, Ob: `Opposed`

### The Puppeteer
A giant stick-figure, shrouded in swirling darkness and blurred edges. All corpses, no matter how old, within `300` Fields around the Puppeteer begin to move again. They arise from their tombs, graves and battlefields, to enact terrible vengeance on the living. The Puppeteer lasts for several days. Should The Puppeteer be called again from The Veil in the time it is already present, then several more days will be added to the time it may escape The Veil. 

* **Tags**: Veil-Entity

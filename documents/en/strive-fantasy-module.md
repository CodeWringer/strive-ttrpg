<div style="text-align: center; font-size: 6rem; line-height: 4rem; margin-top: 2.5rem;">STRIVE</div>
<div style="text-align: center; font-size: 4rem">Fantasy Module</div>
<div style="text-align: center; font-size: 1rem">Version 12 (Playtest)</div>

# Introduction
This is the Module containing the rules enabling play in a medieval fantasy game world, which includes supernatural monsters and magic. Only the differences and additions to the core rules are included in this document. 

This Module is best suited for a medium fantasy setting. It introduces magic, which is a **powerful** tool, that comes with great risk. Mages who exert themselves too much may fail their spell cast, which results in a Backfire. But the likelihood of failure is manageable.

The Module introduces:
* The [Arcana](#arcana-arc) Attribute.
* [Magic](#magic) rules.
* Medieval/fantasy themed [Armors](#armor), [Shields](#shield-types), [General Assets](#general-assets), [Weapons](#weapon-families) and [Skills](#lists-of-skills).

There is a [compendium document](./strive-fantasy-game-masters-resource.md) reserved solely for the GM, containing additional resources for them to draw from.

# Table of Contents
- [Introduction](#introduction)
- [Table of Contents](#table-of-contents)
- [Glossary](#glossary)
- [Credits](#credits)
- [License](#license)
- [Character](#character)
  - [Attributes](#attributes)
    - [Arcana (Arc)](#arcana-arc)
  - [Corruption](#corruption)
- [Magic](#magic)
  - [Testing Magic](#testing-magic)
  - [Magic Spell](#magic-spell)
    - [Spell Intensity (SI)](#spell-intensity-si)
    - [Spell Duration](#spell-duration)
    - [Spell-Backfire](#spell-backfire)
    - [Spell Construction](#spell-construction)
      - [Spell Modifiers](#spell-modifiers)
  - [Arcane Overheat \& Slag](#arcane-overheat--slag)
  - [Rituals](#rituals)
  - [Magic Negation](#magic-negation)
  - [Protection From Magic](#protection-from-magic)
  - [Magic Echoes](#magic-echoes)
  - [Magic Things](#magic-things)
    - [Abyssalite](#abyssalite)
    - [Amberite](#amberite)
    - [Ambersteel](#ambersteel)
    - [Arcane Engine](#arcane-engine)
    - [Cerebillium](#cerebillium)
    - [Crystal Magic](#crystal-magic)
      - [Equipment Crystals](#equipment-crystals)
        - [Sockets](#sockets)
        - [Synergies](#synergies)
      - [Integrated Crystals](#integrated-crystals)
    - [Runes](#runes)
      - [Using Runes](#using-runes)
      - [Creating Runes](#creating-runes)
    - [Magic Scrolls](#magic-scrolls)
      - [Using Magic Scrolls](#using-magic-scrolls)
      - [Creating Magic Scrolls](#creating-magic-scrolls)
    - [Malevite](#malevite)
      - [Malevite Side-Effects](#malevite-side-effects)
    - [Memorum](#memorum)
    - [Magical Assets](#magical-assets)
      - [Magic Asset Medium](#magic-asset-medium)
      - [Magic Asset Target](#magic-asset-target)
      - [Magic Asset Trigger](#magic-asset-trigger)
      - [Magic Asset Effect](#magic-asset-effect)
      - [Magic Asset Manifestation](#magic-asset-manifestation)
      - [Magic Asset Duration](#magic-asset-duration)
  - [Magic Momentum Actions](#magic-momentum-actions)
- [The Veil](#the-veil)
- [Appendix](#appendix)
  - [Character Creation](#character-creation)
    - [Determine Abilities](#determine-abilities)
      - [Choosing Attributes](#choosing-attributes)
        - [Manual Attribute Assignment](#manual-attribute-assignment)
        - [Semi-Random Attribute Assignment](#semi-random-attribute-assignment)
      - [Choosing Skills](#choosing-skills)
  - [Assets Appendix](#assets-appendix)
    - [General Assets](#general-assets)
    - [Armor](#armor)
      - [Armor Traits](#armor-traits)
      - [Light Armor](#light-armor)
      - [Medium Armor](#medium-armor)
      - [Heavy Armor](#heavy-armor)
    - [Shield Types](#shield-types)
      - [Shield Traits](#shield-traits)
      - [Light Shield](#light-shield)
      - [Medium Shield](#medium-shield)
      - [Heavy Shield](#heavy-shield)
    - [Weapon Families](#weapon-families)
      - [Axe](#axe)
      - [Chained Blade](#chained-blade)
      - [Crusher](#crusher)
      - [Light Blade](#light-blade)
      - [Long Blade](#long-blade)
      - [Polearm](#polearm)
      - [Short-Bow](#short-bow)
      - [Longbow](#longbow)
      - [Crossbow](#crossbow)
      - [Firearm](#firearm)
    - [Weapon Traits](#weapon-traits)
    - [Magical Assets](#magical-assets-1)
    - [Magic Crystals](#magic-crystals)
      - [Magic Crystal Synergies](#magic-crystal-synergies)
  - [Lists of Skills](#lists-of-skills)
    - [Physical Skills](#physical-skills)
      - [Rune-Using (Agi/Wit)](#rune-using-agiwit)
      - [Sailing (Awar/Wit)](#sailing-awarwit)
      - [Weapon \<Axe\> (Str/Str)](#weapon-axe-strstr)
      - [Weapon \<Light Blade\> (Agi/Str)](#weapon-light-blade-agistr)
      - [Weapon \<Long Blade\> (Agi/Str)](#weapon-long-blade-agistr)
      - [Weapon \<Chained Blade\> (Agi/Agi)](#weapon-chained-blade-agiagi)
      - [Weapon \<Crusher\> (Str/Tough)](#weapon-crusher-strtough)
      - [Weapon \<Polearm\> (Str/Tough)](#weapon-polearm-strtough)
      - [Weapon \<Short-Bow\> (Agi/Awar)](#weapon-short-bow-agiawar)
      - [Weapon \<Longbow\> (Awar/Str)](#weapon-longbow-awarstr)
      - [Weapon \<Crossbow\> (Awar/Awar)](#weapon-crossbow-awarawar)
      - [Weapon \<Firearm\> (Awar/Tough)](#weapon-firearm-awartough)
    - [Knowledge Skills](#knowledge-skills)
      - [Heraldry (Awar/Wit)](#heraldry-awarwit)
      - [Magic School \< School \> (\< Attribute \>)](#magic-school--school---attribute-)
    - [Artisan Skills](#artisan-skills)
      - [Armor Smithing (Str/Wit)](#armor-smithing-strwit)
      - [Ambersmithing (Str/Wit)](#ambersmithing-strwit)
      - [Alchemy (Arc/Wit)](#alchemy-arcwit)
      - [Brewing (Wit/Wit)](#brewing-witwit)
      - [Blacksmithing (Agi/Str)](#blacksmithing-agistr)
      - [Bow-Making (Agi/Awar)](#bow-making-agiawar)
      - [Carpentry (Agi/Str)](#carpentry-agistr)
      - [Clothesmaking (Agi/Wit)](#clothesmaking-agiwit)
      - [Engineering (Agi/Wit)](#engineering-agiwit)
      - [Fletching (Agi/Awar)](#fletching-agiawar)
      - [Glass-Blowing (Agi/Agi)](#glass-blowing-agiagi)
      - [Goldsmithing (Agi/Agi)](#goldsmithing-agiagi)
      - [Leatherworking (Agi/Wit)](#leatherworking-agiwit)
      - [Masonry (Str/Tough)](#masonry-strtough)
      - [Rune-Smithing (Arc/Wit)](#rune-smithing-arcwit)
      - [Shield-Making (Str/Wit)](#shield-making-strwit)
      - [Tanning/Skinning (Agi/Tough)](#tanningskinning-agitough)
      - [Weapon Smithing (Str/Wit)](#weapon-smithing-strwit)
      - [Woodcarving (Agi/Agi)](#woodcarving-agiagi)
    - [Special Skills](#special-skills)
      - [Psionics (Arc/Wit)](#psionics-arcwit)
  - [List of Magic Schools](#list-of-magic-schools)
    - [Aeromancy (Arc/Agi)](#aeromancy-arcagi)
    - [Artificing (Arc/Wit)](#artificing-arcwit)
    - [Alteration (Arc/Wit)](#alteration-arcwit)
      - [Werewolf-Shape](#werewolf-shape)
      - [Werebear-Shape](#werebear-shape)
    - [Cryomancy (Arc/Arc)](#cryomancy-arcarc)
    - [Demonology (Arc/Wit)](#demonology-arcwit)
    - [Divination (Arc/Wit)](#divination-arcwit)
    - [Electromancy (Agi/Arc)](#electromancy-agiarc)
    - [Hexing (Arc/Arc)](#hexing-arcarc)
    - [Hydromancy (Agi/Arc)](#hydromancy-agiarc)
    - [Illusion (Arc/Awar)](#illusion-arcawar)
    - [Pyromancy (Arc/Arc)](#pyromancy-arcarc)
    - [Restoration (Arc/Awar)](#restoration-arcawar)
    - [Sanguinomancy (Arc/Tough)](#sanguinomancy-arctough)
    - [Soul-Binding (Arc/Tough)](#soul-binding-arctough)
    - [Telekinesis (Arc/Agi)](#telekinesis-arcagi)
    - [Telepathy (Arc/Wit)](#telepathy-arcwit)
  - [List of Illnesses](#list-of-illnesses)
  - [List of Character Traits](#list-of-character-traits)
    - [Anti-Mage](#anti-mage)
    - [Armored Confidence](#armored-confidence)
    - [Breath Weapon](#breath-weapon)
    - [Hot-Head](#hot-head)
    - [Radiator](#radiator)
    - [Tempered](#tempered)
  - [Archetype Characters](#archetype-characters)
    - [The Arcaenologist](#the-arcaenologist)
    - [The Performer](#the-performer)
    - [The Surgeon](#the-surgeon)
    - [The Tired Monster Hunter](#the-tired-monster-hunter)
    - [The Warboss](#the-warboss)
- [Game-Mastery](#game-mastery)
- [NPC Builder](#npc-builder)
  - [Legendary Actions](#legendary-actions)
    - [The Ritual Must Complete! (-4 Points; +4 CR)](#the-ritual-must-complete--4-points-4-cr)
- [Your World](#your-world)
  - [Fantasy Player Species](#fantasy-player-species)
    - [Human](#human)
    - [Bird-Folk](#bird-folk)
    - [Cat-Folk](#cat-folk)
      - [Tiger-Cat-Folk](#tiger-cat-folk)
      - [Lean Cat-Folk](#lean-cat-folk)
    - [Rodent-Folk](#rodent-folk)
      - [Urban Rodent-Folk](#urban-rodent-folk)
      - [Desert Rodent-Folk](#desert-rodent-folk)
      - [Jungle Rodent-Folk](#jungle-rodent-folk)
    - [Wolf-Folk](#wolf-folk)
- [Creature Compendium](#creature-compendium)
  - [Abyssal](#abyssal)
    - [Foggart](#foggart)
    - [Mycoslug](#mycoslug)
  - [Aquatic](#aquatic)
    - [Bog-Monster](#bog-monster)
    - [Fishman](#fishman)
    - [Fishman Champion](#fishman-champion)
    - [Flying Carpet](#flying-carpet)
  - [Cursed](#cursed)
    - [Werewolf](#werewolf)
  - [Corruptions](#corruptions)
    - [Hunched Dread](#hunched-dread)
    - [Huskfallen](#huskfallen)
    - [Tentacled Tarbeast](#tentacled-tarbeast)
      - [The Flesh is Malleable](#the-flesh-is-malleable)
    - [Threaded Puppeteer](#threaded-puppeteer)
    - [Time-Eater](#time-eater)
  - [Dragons](#dragons)
    - [Faery Dragon](#faery-dragon)
    - [Primal Dragon](#primal-dragon)
    - [Salamander](#salamander)
    - [Wyvern](#wyvern)
  - [Insectoid](#insectoid)
    - [Land Shark](#land-shark)
    - [Winged Scolopendra](#winged-scolopendra)
  - [Demons](#demons)
    - [Demon Hostility](#demon-hostility)
      - [Consuming Rage](#consuming-rage)
      - [Molten Envy](#molten-envy)
    - [Major Demon Hostility](#major-demon-hostility)
      - [Hell On Earth](#hell-on-earth)
      - [Darkness Is Coming!](#darkness-is-coming)
      - [Drown In Grief!](#drown-in-grief)
    - [Lesser Demons](#lesser-demons)
      - [Lesser Demon of Hatred](#lesser-demon-of-hatred)
      - [Dread Guard](#dread-guard)
      - [Faceless Hunter](#faceless-hunter)
      - [Lesser Wendigo](#lesser-wendigo)
      - [Possessed Zombie](#possessed-zombie)
      - [Ravenling](#ravenling)
      - [Spineling](#spineling)
      - [Taskmaster](#taskmaster)
    - [Greater Demons](#greater-demons)
      - [Greater Demon Of Hatred](#greater-demon-of-hatred)
        - [First Stage](#first-stage)
        - [Second Stage](#second-stage)
          - [Unstoppable Hatred](#unstoppable-hatred)
      - [Greater Wendigo](#greater-wendigo)
          - [Growing Darkness](#growing-darkness)
      - [Greater Demon of Engorgement](#greater-demon-of-engorgement)
      - [Doom Bringer](#doom-bringer)
      - [Hollow Gazer](#hollow-gazer)
      - [Preacher](#preacher)
  - [Reptilian](#reptilian)
    - [Basilisk](#basilisk)
    - [Centeel](#centeel)
  - [Swine-Beasts](#swine-beasts)
    - [Swine Do Not Negotiate](#swine-do-not-negotiate)
    - [Swine Tactics](#swine-tactics)
    - [Swine Hostility](#swine-hostility)
      - [Demonic Blood](#demonic-blood)
      - [Filth \& Darkness](#filth--darkness)
    - [Swine Belcher](#swine-belcher)
    - [Swine Champion](#swine-champion)
    - [Swine Lunger](#swine-lunger)
    - [Swine Ogre](#swine-ogre)
    - [Swine Shaman](#swine-shaman)
    - [Swine Skewerer](#swine-skewerer)
    - [Swine Slasher](#swine-slasher)
    - [Swine Stomper](#swine-stomper)
  - [Terronid Swarm](#terronid-swarm)
    - [Terronid Elder](#terronid-elder)
    - [Terronid Floater](#terronid-floater)
    - [Terronid Queen](#terronid-queen)
    - [Terronid Sentinel](#terronid-sentinel)
    - [Terronid Warrior](#terronid-warrior)
    - [Terronid Worker](#terronid-worker)
  - [Veil Entities](#veil-entities)
    - [The Monolith](#the-monolith)
    - [Perfection](#perfection)
    - [The Tar Mycelium](#the-tar-mycelium)
    - [Cacophony of Flesh](#cacophony-of-flesh)
    - [The Puppeteer](#the-puppeteer)
  - [Undead](#undead)
    - [Undead Hostility](#undead-hostility)
      - [Rise Again](#rise-again)
    - [Alp](#alp)
    - [Bloated Shambler](#bloated-shambler)
    - [Bone Spider](#bone-spider)
    - [Ghoul](#ghoul)
    - [Revenant](#revenant)
    - [Spine Thresher](#spine-thresher)
    - [Terrorghast](#terrorghast)
    - [Zombie](#zombie)
  - [Voidlings](#voidlings)
    - [Void's Breath](#voids-breath)
    - [Void's Hunger](#voids-hunger)
    - [Void's Lament](#voids-lament)

# Glossary

| Term                                                        | Meaning / Description  |
| ----------------------------------------------------------- | ---------------------- |
| [Abyssalite](#abyssalite)                                   | A material that amplifies the flow of magic. Can be processed into Runes and Magic Scrolls. |
| [Amberite](#amberite)                                       | A material that dampens the flow of magic. Can be processed into Ambersteel. |
| [Ambersteel](#ambersteel)                                   | A material that strongly dampens the flow of magic. |
| [Arcana (Arc)](#arcana-arc)                                 | An Attribute that describes a Character's innate mastery of magic. Finds use in determining Arcane Overheat thresholds. |
| [Arcane Engine](#arcane-engine)                             | Enables the use of impure Malevite Orbs. |
| [Arcane Overheat](#arcane-overheat--slag)                   | A number that builds up within a Character as they utilize magic, which is easily reduced. |
| [Arcane Slag](#arcane-overheat--slag)                       | A number that builds up within a Character as they utilize magic, which lowers only slowly. |
| [Arcanosphere](#magic)                                      | An invisible force that spans the world, which enables the use of magic. |
| [Broiling Arcane Overheat](#arcane-overheat--slag)          | The third Arcane Overheat threshold, which is *perilous*. |
| [Cerebillium](#cerebillium)                                 | A material that can *think*. Commonly used as the brains of golems and other such constructs. |
| [Cold Arcane Overheat](#arcane-overheat--slag)              | The first Arcane Overheat threshold, which is *mostly safe*. |
| [Consuming Arcane Overheat](#arcane-overheat--slag)         | The fourth and final Arcane Overheat threshold, which is *mortally perilous*. |
| [Crystal](#crystal-magic)                                   | An Asset that grants bespoke passive Boons or active Spells, separate from the Schools of Magic. |
| [Magic Echo](#magic-echoes)                                 | The residual disturbance of the Arcanosphere after the use of a Spell. |
| [Magic Negation](#magic-negation)                           | The ability to negate another mage's Spell. |
| [Magic School](#magic-school--school---attribute-)          | A special Skill that enables one type of magic use. |
| [Magic Scroll](#magic-scrolls)                              | An one-time use Asset that allows even non-mages to cast magic. |
| [Magic Spell](#magic)                                       | The name of a Magic School Skill's Expertises. Basically: magic Expertise -> Spell. |
| [Malevite](#arcane-engine)                                  | An artificial material made from the blood of mages or magical creatures. Allows very strong manipulation of the Arcanosphere. |
| [maximum Intensity](#spell-intensity-si)                    | A Magic School's Level sets the maximum Spell Intensity that a Spell can have. |
| [Memorum](#memorum)                                         | A fungus that can capture and preserve thoughts, emotions, Magic Echoes and even raw knowledge. |
| [OPN](#psionics-arcwit)                                     | Openness to [The Veil](#the-veil). |
| [Rune](#runes)                                              | An Asset that allows even non-mages to cast magic at will. |
| [SI](#spell-intensity-si)                                   | Spell Intensity dictates the strength of magic use. |
| [Smoldering Arcane Overheat](#arcane-overheat--slag)        | The second Arcane Overheat threshold, which is *risky*. |
| [Spell-Backfire](#spell-backfire)                           | Magic is risky. Failing a Test of a Magic School may result in a Spell-Backfire, which always causes some penalty for the mage, instead of their intended target(s). |
| [The Veil](#the-veil)                                       | The place that transcends this, or any, universe. The path to true enlightenment and absolute madness. |

# Credits
**Designer**: Nicolas 'Krubi' H.

My two small, yet inexorable groups of playtesters, whose feedback has been invaluable, without whom this game would not be any where near where it is now and who keep me motivated!

# License
This official STRIVE Module is licensed unter the same license as the STRIVE Core rules, which can be found at the following link. 
* https://github.com/CodeWringer/strive-ttrpg/blob/develop/documents/en/strive-core.md#license

# Character
New in this Module, is the Attribute [Arcana](#arcana-arc), which governs a Character's capacity for magic. 

## Attributes
Supplements to the [Core Attribute rules](./strive-core.md#attributes). 

### Arcana (Arc)
<img src="../../img/arcana.svg" style="width: 3rem; height: 3rem;"></img> Governs a Character's ability to control and sense magic flow, casting magic Spells or detecting lingering magic. 

This is the only Attribute that can have a Level of `0`, meaning playing a mage is a deliberate choice. 

Used to determine the [Arcane Overheat](#arcane-overheat--slag) thresholds.

## Corruption
A [Health Condition](./strive-core.md#condition) that, when it reaches `10`, causes the victim to mutate into a [Corruption monster](#corruptions)!

* Graded
  * `Corruption >= 2`: `-1D` to **all** Tests.
  * `Corruption >= 5`: Suffer `3` Pure Damage every Tick. 
  * `Corruption >= 7`: Once a Round, suffer `1` random [Mutation](./strive-core.md#list-of-mutations). 
* Shrug Off: `-1` point with a [Medicine](./strive-core.md#medicine-agiwit), [Surgery](./strive-core.md#surgery-agiwit), [Restoration](#restoration-arcawar) or [Artificing](#artificing-arcwit) [Test](#tests) with Ob `2`. 
* Automatic Shrug-Off: `-1` point at the end of the Turn. 

# Magic
For this supplement, magic is assumed to be a mostly invisible supernatural force that runs all throughout, like a magnetosphere. Perhaps it could be called the *Arcanosphere*. How magic manifests itself, is up to the world the GM is running. Is there a verbal component? Must the mage trace arcane symbols into the air or onto some surface? Are the magical currents visible and glow eerily? This supplement makes no assumptions in this regard. 

Only a Character with [Arcana](#arcana-arc) can cast magic at will. What kind of magic, depends on the [Magic Schools](#list-of-magic-schools) the Character knows. There are offensive, defensive and manipulative [Schools Of Magic](#list-of-magic-schools). 

There may also be magic artifacts that can either cause magical effects on their own, or through Character interaction. With such artifacts, it may be possible for non-mages to cast magic. For that, see [Runes](#runes) and [Scrolls](#magic-scrolls). 

A *magic Spell* is the intended effect of using a [Magic School's](#magic-school--school---attribute-) [Expertises](./strive-core.md#expertise). Using such an Expertise is also referred to as *casting magic*, *casting a Spell* or other similar wordings. In mechanical terms, the [Expertises](./strive-core.md#expertise) are the **Spells** of a [School Of Magic](#list-of-magic-schools).

A mage can fail their [Test](./strive-core.md#tests) and thus suffer a [Spell-Backfire](#spell-backfire), which usually results in negative effects for the caster, instead of their intended target. 

[Spell Intensity](#spell-intensity-si) sets the strength of a magic Spell and how much [Arcane Overheat & Slag](#arcane-overheat--slag) it causes. 

## Testing Magic
[Testing](./strive-core.md#tests) a [Magic School Skill](#magic-school--school---attribute-), in order to cast a *magic Spell*, works as follows:

1. Determine the [Spell Intensity](#spell-intensity-si) (SI) to use. 
   1. The Level in the corresponding [Magic School Skill](#magic-school--school---attribute-) determines the maximum [SI](#spell-intensity-si) that can be picked. 
   1. Note that any Spell **must** be cast with a SI of *at least* `1`. This includes Learning Skills. 
2. Determine the Test's Ob. 
   1. Some Spells require an [Opposed Test](./strive-core.md#opposed-test), while others have a fixed or dynamic Ob, based on some formula. 
3. The dice for the Test are rolled. 
4. The Arcane Overheat dice are rolled, if necessary. They may cause [Spell-Backfires](#spell-backfire). 
5. Convert the SI to [Arcane Overheat & Slag](#arcane-overheat--slag). This **always** happens *after* the Spell is cast!
   1. If this brings the mage to a new [Arcane Overheat](#arcane-overheat--slag) threshold, its effects now apply. 

## Magic Spell


### Spell Intensity (SI)
**Spell Intensity (SI)** is the strength at which a magic spell is being cast. A higher number causes stronger and further reaching effects, but also more [Arcane Overheat & Slag](#arcane-overheat--slag). 

A spell's **maximum Intensity** is dictated by the Level in the corresponding [Magic School Skill](#magic-school--school---attribute-). However, the minimum SI for a spell cast is **always** `1`. 

### Spell Duration
All Spells may have a variable duration, including the pre-defined Spell Catalogues. 

In the following table:
* **Duration** defines how long a Spell lasts. 
* **Level** defines the Level the mage must have in the respective [School of Magic](#magic-school--school---attribute-) to be allowed to use a particular Duration.
* **AP** modifies the AP cost. E.g. `+1` means the Spell costs one more AP to cast. 

| Duration                                                          | Level | AP   |
| ----------------------------------------------------------------- | ----- | ---- |
| **Momentary** / **Burst**                                         | **0** |      |
| `SI` **Turns**                                                    | **1** | `+1` |
| Sustained via [**Concentration**](./strive-core.md#concentration) | **3** | `+1` |

### Spell-Backfire
A **Spell-Backfire** is a critical blunder of a mage! They suffer negative effects and their Spell does not get cast the way they intended!

Usually, a Magic Schools notes the effects of a Backfire. In case there are no specific effects, the mage suffers `+1` [Strain](./strive-core.md#stamina--strain). 

It is possible for another nearby mage to prevent the Spell-Backfire, if they [negate the Spell](#magic-negation) as a Reaction. This also applies even if the Spell wouldn't affect them. If the other mage's attempt to negate the Spell *also* Backfires, then both of the mages suffer the Spell's effect at one greater [Intensity](#spell-intensity-si) level. 

A Spell-Backfire may occur when a mage suffers from [Arcane Overheat](#arcane-overheat--slag). 

### Spell Construction
It is possible for both players and GM to construct their own Magic Spells! Doing so is fairly easy - you pick a **Phenomenon** from a [Magic School](#list-of-magic-schools) and then combine it with the [Spell Modifiers](#spell-modifiers), write down your creation and it's good to go. The pre-defined Spell catalogues are in fact constructed from the same parameters. You can use them as reference when creating your own. 

A Phenomenon is one of a Magic School's basic capabilities - what a Spell *actually does*. Every Magic School has at least one of these. 

#### Spell Modifiers
When compiling a new Spell, it requires **one** of each of the following **Spell Modifiers**.

In the following table:
* **Geometry** defines the shape and volume of the magic manifestation. 
* **Level** defines the Level the mage must have in the respective [School of Magic](#magic-school--school---attribute-) to be allowed to use a particular Geometry.
* **Targets** defines how many objects and/or creatures can be affected. 
* **Range** defines how far from the caster the effect may start. `1` implies adjacency. 
* The **Ob** must be met in a Test, to successfully cast the Spell. In case a Spell targets an object that cannot Oppose the Test, you instead Test against the chosen SI. 
* **AP** modifies the AP cost. E.g. `+1` means the Spell costs one more AP to cast. 
* **SI** modifies the effective SI used to determine the magnitude of the Spell's effects. A larger Geometry results in a weaker Spell, as it is more difficult to fill the volume with the desired magic. 

| Geometry                                                              | Level | Targets  | Range     | Ob                        | AP   | SI   |
| --------------------------------------------------------------------- | ----- | -------- | ----------| ------------------------- | ---- | ---- |
| **Touch**                                                             | **0** | `1`      | `1`       | `Opposed - SI` / `SI`     |      | `+1` |
| **Point**                                                             | **1** | `SI`     | `SI * 2`  | `Opposed` / `SI`          |      |      |
| **Object** / **Surface**, up to `SI * 3` Squares in diameter.         | **2** | `AoE`    | `SI * 3`  | `SI`                      |      |      |
| **Line** / **Cone**, up to `SI * 4` Squares far.                      | **3** | `AoE`    | `1`       | `SI + 1`                  | `+1` | `-1` |
| **Sphere** / **Ring** / **Cube**, up to `SI * 2` Squares in diameter. | **4** | `AoE`    | `SI * 3`  | `SI + 1`                  | `+1` | `-1` |

## Arcane Overheat & Slag
Magic takes a toll on the caster's body and mind. As magic currents flow through their body, **Arcane Overheat** and **Arcane Slag** build up within them. Too much Arcane Overheat, and the mage will suffer various negative effects! 

**Arcane Slag** is the build-up of residual magical currents within the Character's body. You can think of these like residual radioactive particles, that only slowly escape the body, albeit less immediately harmful. 

A Character's base Arcance Overheat can never be less than their current Arcane Slag.

> A Character with an Arcane Slag of `3`, always has at least `3` Arcane Overheat!

When a mage casts magic, **one third** (RD and minimum `1`) of the [Spell Intensity](#spell-intensity-si) they choose equals the amount of Arcane Slag that builds up within them. The other two thirds turn into [Arcane Overheat](#arcane-overheat--slag). 

> = A spell cast at SI `1` causes `+1` Arcane Slag and *no* Arcane Overheat. 
> 
> = A spell cast at SI `3` causes `+1` Arcane Slag and `+2` Arcane Overheat. 
> 
> = A spell cast at SI `7` causes `+2` Arcane Slag and `+5` Arcane Overheat. 

The [Arcana](#arcana-arc) Attribute determines several thresholds. If the Character has an [Arcana](#arcana-arc) Level of less than `1`, calculate the thresholds as if it was Level `1`. That means non-mages have such thresholds, too! 

* **Cold**: Up to and including the `Arcana Level` is **safe**. 
  * [Spell-Backfires](#spell-backfire) cannot occur. 
* **Smoldering**: Up to and including the `Arcana Level * 2` is **risky**. 
  * For every Spell, you must roll `1D6`, if the die comes up as a `1`, you suffer a Spell-Backfire!
  * All spells are super-charged, with an automatic and free `+1` SI. 
* **Broiling**: Up to and including the `Arcana Level * 3` is **perilous**. 
  * For every Spell, you must roll `2D6`, if any die comes up as a `1`, you suffer a Spell-Backfire!
  * All spells are super-charged, with an automatic and free `+2` SI. 
* **Consuming**: Anything past the point of Broiling is **mortally perilous**. 
  * For every Spell, you must roll `3D6`, if any die comes up as a `1`, you suffer a Spell-Backfire!
  * All spells are super-charged, with an automatic and free `+3` SI. 
  * Suffer `1D8 + 2` [Pure Damage](./strive-core.md#damage-types) every [Tick](./strive-core.md#ticks). At the end of every tick, reduces [Arcane Overheat & Slag](#arcane-overheat--slag) by `-1` point, each. 

> The thresholds of a mage with an Arcana of `3` are: `0-3` Cold, `4-6` Smoldering, `7-9` Broiling and `10+` Consuming. 

At the start of every Turn, or every `5` seconds outside combat, a mage automatically reduces their Arcane Overheat by `-1` point. They can actively **vent** their Arcane Overheat further - one point per [AP](./strive-core.md#action-points-ap) spent. 

`-1` point of Arcane Slag automatically leaves the Character's body, every QoD. If that time is spent in a [Full Rest](./strive-core.md#resting), then `-2` points leave the body, instead. 

Arcane Slag *can* affect non-mages, too! That implies they can also suffer Arcane Overheat (although that does not make them mages)! 

## Rituals
Some magical effects are too powerful or complex to be produced through ordinary Spellcasting. These require a **Ritual**, which requires a carefully prepared environment, that must be arcanically charged before its magic can be unleashed. As such, Rituals are longer-term and stationary activities. 

All Rituals have two stages they go through: 
* The **Preparation** stage sets up the Ritual site ahead of any actual magic being cast. The amount of preparation is proportional to the Ritual's scale and complexity. Interruptions during this stage only halt or revert preparation work. 
* The **Channeling** stage builds up the **Arcanic Charge** of the environment. Once sufficiently charged, the Ritual's magic can be unleashed. Interruptions during this stage can cause catastrophic failure of the Ritual! 

The main difference to ordinaly Spellcasting is that Rituals **cannot fail**, *unless* interrupted during a **Channeling Phase**! 

### Ritualists
Every Ritual has one **Main Ritualist**, who leads the Ritual and ultimately controls the magic. Other mages - provided they possess the required magical knowledge - may join in as **Supporting Ritualists**, to accelerate the Ritual's Preparation stage and to ensure the Channeling stage is more robust against interruption. 

An arbitrary number of Supporting Ritualists may accelerate the Preparation stage, while the same is not true for the Channeling stage. Every Ritual specifies the minimum of Ritualists required and maximum number allowed during its Channeling Phases. Particularly powerful or consequential Rituals require more Ritualists at minimum, while all Rituals only support up to a certain maximum number of Ritualists.

During the Channeling Phases, every Ritualist beyond the minimum amount required serves as a safety measure - should one of them become incapacitated or lose their Concentration, the Ritual can continue as long as the Main Ritualist remains focused and the minimum number of active Ritualists is maintained.

The Main Ritualist must participate in every Channeling Phase and perform the final Test.

### Preparing a Ritual
Every Ritual has certain prerequisites that must be met before any channeling can begin, further discussed below:
1. A required resource.
2. Required magical knowledge.
3. A prepared environment.

#### Required Resource
Every Ritual requires a specific resource that is relevant to its magical purpose. This may be an already established magical material, such as Abyssalite or Malevite, a suitable Crystal, or another resource determined by the GM. The Ritual's description specifies the required resource and whether it is consumed, altered or remains intact after the Ritual is completed.

#### Required Magical Knowledge
Every Ritual has a specified Magic School and minimum School Level. All Ritualists, including the Main Ritualist and any Supporting Ritualists, must possess at least this Level in the relevant School. Only Characters with the required magical knowledge may participate in preparing or channeling the Ritual. Ordinary assistants cannot contribute Progress.

#### Prepared Environment
The environment in which a Ritual is performed must be prepared beforehand to facilitate the flow of magic. This may involve drawing symbols and summoning circles, placing resources at specific locations, establishing their correct orientation, or performing other occult activities. The required degree of preparation depends on the scale and consequences of the Ritual. 

Preparing the environment is mostly handled as a [Project](./strive-core.md#projects), with two differences:
1. It is impossible to Push On for a Ritual. The Required Progress determined at the start of the Ritual's preparation is thus final. 
2. Preparation does not require Project Tests. Once all Required Progress has been made and all other prerequisites have been met, the environment is ready.

| Preparation    | Required Progress  | Work-Rate | Description |
| ---------------| ------------------ | --------- | ----------- |
| **Simple**     | 15                 | 3 / QoD   | A modestly prepared area with a few symbols, markings and carefully placed components. Can usually be prepared without specialized facilities. |
| **Elaborate**  | 30                 | 2 / QoD   | A dedicated ritual site, with carefully constructed symbols, numerous components and precise arrangements. Requires substantial work and specialized materials. |
| **Monumental** | 45                 | 1 / QoD   | An extensive, highly specialized environment, potentially spanning a large area or multiple locations. Requires immense effort, rare resources and precise execution. |

Only Ritualists - i.e. other mages with the required magical knowledge - may contribute to this Project. Every Work-Session, each participating Ritualist (including the Main Ritualist) adds `+1` Progress. Thus, the more Ritualists working on the same Ritual, the faster its environment can be prepared.

Interruptions during preparation merely halt the work, but never cause a Backfire or other magical consequences. Progress is retained unless the interruption physically damages or undoes part of the preparation, in which case the GM may reduce the current Progress accordingly. 

### Channeling a Ritual
Once the Preparation stage is complete, the Channeling stage may begin. A Ritual consists of one or more **Channeling Phases**. Each such phase requires the Ritualists to actively and uninterruptedly channel magic into the environment for a specified amount of time. Depending on the Ritual, a phase may take only a few Rounds or up to an entire QoD. Every completed Channeling Phase increases the Ritual's [SI](#spell-intensity-si) by `+1` point. 

Every Ritual specifies:
* **Mandatory Phases:** The minimum number of Channeling Phases required.
* **Channeling Time:** The time required to complete each phase.
* **Maximum SI:** The maximum strength the Ritual can attain.

All mandatory phases must be completed before the Ritual may be finished. Once these have been completed, the Main Ritualist may choose to finish the Ritual or add another Channeling Phase to further increase its strength, up to the maximum allowed SI. Once the maximum has been reached, the Ritual must be completed.

#### Maintaining Concentration
During a Channeling Phase, every active Ritualist must maintain their Concentration. If the Main Ritualist's Concentration is broken, the Ritual immediately fails. If a supporting Ritualist loses their Concentration, they cease to participate in the current phase. The Ritual fails if the number of remaining active Ritualists falls below the required minimum.

Having more Ritualists than necessary does not increase the Ritual's speed or strength. Their only purpose during channeling is to provide a safety margin against interruptions.

#### Pauses Between Channeling Phases
The Ritualists do not need to channel continuously. They may take breaks between completed Channeling Phases, allowing them to rest and recover before continuing.

After a Channeling Phase has been completed, the Ritual's environment retains its accumulated charge - that is, SI - for `2` QoDs. If no further Channeling Phase is completed during this time, the charge begins to dissipate. The Ritual's SI decreases by `-1` point for every additional QoD that passes without a new Channeling Phase.

If the SI falls below the Ritual's required minimum, the Ritual cannot be completed until sufficient charge has been restored through further Channeling Phases. If its SI reaches `0`, all accumulated magical energy dissipates and the mandatory Channeling Phases must be performed again.

The environmental preparation itself remains intact.

#### Magical Manifestations
As the Ritual's SI grows, the prepared environment begins to manifest signs of the gathering magical energy. These manifestations should gradually become more pronounced and ominous as the Ritual approaches completion. They serve as a narrative indication of the Ritual's progress and give observers an opportunity to recognize and investigate what is happening.

The GM determines the manifestations appropriate to the Ritual and its current SI. Examples include:
* **Early manifestations:** Strange noises, unnatural temperature changes, flickering lights, faint whispers or unusual movements in the surrounding environment.
* **Advanced manifestations:** Illusory visions, distorted sounds, unnatural shadows, unusual weather and the appearance of magical disturbances.
* **Powerful manifestations:** Physical changes to the environment, spatial distortions, objects moving on their own, supernatural creatures appearing or other phenomena directly related to the Ritual's intended effect.

#### Completing a Ritual
Once the Main Ritualist decides to finish the Ritual, they must make the appropriate Test using the relevant Magic School. If the Test succeeds, the Ritual manifests as intended. Failing it never prevents the magic from manifesting, but may cause it to behave in unintended ways. Regardless of the Test's outcome, the Ritual is considered completed.

Upon completion, every Ritualist who participated in at least one completed Channeling Phase suffers Arcane Slag equal to one third (RD, minimum `1`) of the Ritual's final SI. No Arcane Slag is accumulated during preparation or between Channeling Phases.

## Magic Negation
It is possible to negate a Spell entirely, by absorbing it. The absorbing mage suffers the Spell's [Arcane Slag & Overheat](#arcane-overheat--slag), as if it was `+1` [SI](#spell-intensity-si) *and* they suffer Pure Damage equal to the actual `SI * 2` (meaning, without the `+1` modification of the SI). No Test is made. 

Another mage's [Spell-Backfire](#spell-backfire) can be negated in the same way.

## Protection From Magic
Armor made from [Ambersteel](#ambersteel) can reduce the Damage suffered through magical sources and reduce the [SI](#spell-intensity-si) of non-damaging spells. 

The [Quality Level](./strive-core.md#projects) of an armor or shield determines how much it protects the wearer. See [Ambersmithing](#ambersmithing-strwit) for the specific numbers. 

## Magic Echoes
Whenever magic is cast, a pale reflection of it remains, invisible to the naked eye, lingering for `SI * 4` QoDs, based on the magic [SI](#spell-intensity-si) when it was cast. 

Those sensitive to magic can detect it and if they know the [Magic School](#magic-school--school---attribute-) whence the spell stems, they instinctively recognize the echo. Otherwise, they may need to succeed an [Arcana](#arcana-arc) Test at Ob `2` to determine the type of magic that was cast. The same Test may also determine an estimate of how old the echo is. 

Each echo has a unique aspect to it, like a finger-print. It is possible to capture a magic echo's finger-print, as well as some of the context when it was cast, in special devices, called [Magic Recorders](#general-assets). 

## Magic Things
No fantasy world would be complete without materials with uses for the supernatural or artifacts of immense power. This section introduces the basics of these things. 

Aside from the materials listed below, you are of course free to invent more as desired. 

### Abyssalite
**Abyssalite** is a hard and brittle mineral, that has the ability to *amplify the flow of magic*. It can only be acquired from the depths of the earth and is fairly rare. 

Its surface is unnaturally smooth and covered in a fine, iridescent shine. Underneath the smooth surface, one searches for depth and color in vain. It is as though the void itself is being contained by that iridescent shell. However, the more magic flows through it, the stronger its shell shines. This means that when any magically gifted creature touches Abyssalite, it shines stronger. 

Abyssalite is a hard and brittle mineral, prone to shattering if too much force is applied. This makes it difficult to shape. It is also fairly heavy, which makes it difficult to carry. A fist-sized Abyssalite chunk has a [Bulk](./strive-core.md#carrying-capacity) of `2`.

A chunk of the stuff grants one greater SI, without causing any additional [Arcane Overheat](#arcane-overheat--slag). In order to use the Abyssalite, the caster **must** be touching it. 

### Amberite
As magic is amplified by [Abyssalite](#abyssalite), its antithesis is called **Amberite**, a metal which dulls the effects of magic and slows any magic flow nearby it. 

Weapons made from Amberite are quite popular with witch and monster hunters alike, although fairly hard to come by, due to the difficulty in Amberite processing. 

Amberite is a crystalline material, that can be molten down and shaped, like iron. It glows weakly and translucently, in the fiery orange of the name-sharing amber stone. Near the edges, the glow fades to a dull reflection, like cooling molten lava. 

It only occurs naturally in a few select places in the world, where the ground offers the right conditions. Amberite grows over time, in the right environment. It can take several decades for a finger-sized crystal to grow to the size of an adult man's forearm. Attempts to cultivate it are met with extreme difficulty. The right conditions for it to thrive are highly dependent on the soil's components, the influence of the Arcanosphere and proximity to volcanic activity. Due to the slow rate at which it grows, an Amberite farmer may not realize the lack of growth until well into a decade later. 

Prolonged exposure to Amberite can cause severe ill-effects with nausea and migranes being common symptoms. 

A fist-sized Amberite chunk is fairly heavy, with a [Bulk](./strive-core.md#carrying-capacity) of `3`. 

### Ambersteel
**Ambersteel** is a strictly anti-magic material. It should enjoy great attention in any fantasy world, where magic is a real and recognizable force. Magic is powerful and fearsome and thus, if not under control, can threaten to cause great pain and destruction. Ambersteel dampens that power and puts shackles on it. 

[Amberite](#amberite) can be processed into Ambersteel, which makes it a hard and flexible metal. The raw material heats slowly and must be kept in the fire for several days and nights, without interruption. When it finally reaches the right temperature, it will glow white, with a purple sheen. At that point, it can be hammered into shape. Constant re-heating ensures it stays at the right temperature and a final quenching in oil mixed with powdered [Abyssalite](#abyssalite) ensures it retains its flexibility and potency. If processed outside the optimal temperature, the material quickly grows brittle and will shatter if any stress is put on it. The Skill to use is [Ambersmithing](#ambersmithing-strwit). 

Due to the length of the process and the difficulty in keeping the right temperature, smiths capable of creating Ambersteel are rare. 

Ambersteel is also a fairly heavy material, albeit slightly lighter than [Amberite](#amberite). A fist-sized chunk has a [Bulk](./strive-core.md#carrying-capacity) of `1`. Weapons, shields and armor made from this material are `+1` [Bulkier](./strive-core.md#carrying-capacity). 

### Arcane Engine
A device that can channel and direct the power of a [Malevite Orb](#malevite) or [Rune](#runes). Can be activated through [Rune-Using](#rune-using-agiwit). 

Arcane Engines are mostly useful either as siege engines or as stationary constant magic casters. The more powerful the used [Malevite Orb](#malevite), the larger the engine. 

Crafting: Work-Rate: `2 / QoD`, PI: `30`, Ob: `+1`, requires:
* [Abyssalite](#abyssalite)
* A sturdy frame-material, like steel

The engine negates `Q` side-effect of the [Malevite Orb](#malevite).

### Cerebillium
**Cerebillium** is an odd material, that resembles white marble, with faintly glowing veins of green and turqoise running through it. This material is unique in that it always creates a small magical current on its own, which flows back and forth through the veins. 

These veins tend to grow more numerous over time and to "connect" with each other, forming an intricate web. This process is slow and it may take years for any significant change to become noticeable. 

These webs eventually become complex enough to form something of a "consciousness". Some of the oldest examples of Cerebillium slabs are said to have the intelligence of a small child!

When sufficient magic is sent flowing through it, the veins glow strongly and change shape, following the current. This can be used to alter the "brain". Alternate methods of altering the brain include scratching out veins, trimming the slab or - most difficult - "teaching". The Cerebillium consciousness is rarely advanced enough to understand morals or other subtle implications. Direct commands may work, but that depends on the density of the web. 

The veins do not spread to other materials. Only the bright marble-like substance seems to find their favor. Thus, cultivating greater amounts of Cerebillium is very difficult and requires synthesization of a very unique chemical compound, which is then left to crystallize over a long time. 

However, if done right, a well-trained Cerebillium core can be employed to animate mechanisms, even entire artifical bodies, enabling the creation of golems.

### Crystal Magic
**Crystals** are magical Assets that can either serve as personal equipment, offering bespoke Boons and/or Spells, or be integrated into a larger mechanical/magical system. 

Crystals differ from Runes in that they cannot hold any Spells from the Schools of Magic, have limited uses, may have varying functions and aren't affected by the repulsion rules.

#### Equipment Crystals
**Equipment Crystals** offer bespoke passive Boons or active Spells, whose potency and drawbacks are scaled by the Crystal's rarity grading:
1. **Common** Crystals offer the weakest Boons, almost always as a trade-off for some Penalty, or instead offer a weaker Spell. 
   1. SI `2`, Ob: `1`, Arcane Slag: `1`
   2. Between `1-5` Charges.
2. **Rare** Crystals offer the strong Boons, frequently as a trade-off for some Penalty, and offer a potent Spell. 
   1. SI `4`, Ob: `2`, Arcane Slag: `1`
   2. Between `1-10` Charges.
3. **Legendary** Crystals offer the strongest Boons, and potential trade-offs, as well as extremely potent Spells. These Crystals offer fantastical abilities that can have a heavy impact on a Character's capabilities. 
   1. SI `6`, Ob: `3`, Arcane Slag: `2`
   2. Between `1-20` Charges.

The number of **Charges** of a Crystal limit how often it can be used. A depleted Crystal ceases to function, entirely. It no longer provides any Boons, Penalties or Spells to use, as long as it is depleted. Unless otherwise noted, Crystals automatically recharge, at a rate of `1 / QoD`. A Charge is always consumed when a Crystal is activated, regardless of any Action's, Test's or other resolution's outcome that it affects. 

Every Equipment Crystal can have one or both of the following functions:
1. A **Spell** that can be invoked as an Action:
   1. This always consumes one of the Crystal's Charges.
   2. This always costs `2` AP.
   3. The user always accumulates Arcane Slag, as determined by the Crystal's rarity.
   4. Requires a [Rune-Using](#rune-using-agiwit) Test, at an Ob determined by the Crystal's rarity. Failing the Test results in the Charge being wasted, and the Spell failing, but there are no Backfire effects. 
2. A **Socket Effect** for when it is inserted into a [Socket](#sockets) on an Asset, modifying how this piece of equipment functions. These are often passive Boons and Penalties that are tied to some condition. 
   1. Whenever a Socket Effect's conditions are fulfilled, you may choose to activate it, which always consumes one Charge. A Socket Effect can only be activated once for every situation that satisfies its conditions. 
   2. Only one Socket Effect may modify the same Action, Test or other resolution. If multiple Socket Effects could apply, choose which one to activate. An exception applies to [Synergies](#magic-crystal-synergies), which can activate together. 
   3. While a Crystal is socketed, any Spell it offers cannot be invoked!

By default, the minimum Bulk for any Crystal is `1`. Crystals cannot have less Bulk than this! 

##### Sockets
Assets of `Q 3+` can have up to `3` Sockets, one for each `Q` above `2`, into which [Crystals](#crystal-magic) may be inserted.

> An Asset of `Q 4` can have at most `2` Sockets. 
> 
> An Asset of `Q 7` can have at most `3` Sockets. 

A Socket can be added to any physically suitable Asset at any time, via [Artificing](#artificing-arcwit), [Armor Smithing](#armor-smithing-strwit), [Weapon Smithing](#weapon-smithing-strwit) and [Blacksmithing](#blacksmithing-agistr). This is a Craft, but not a proper Project, with a Progress Increment of `20` and a Work-Rate of `3 / QoD`. Each Socket requires its own Craft. Sockets have no Quality Level. 

> Physically suitable generally encompasses equippable Assets, such as weapons, shields, armor and clothing, but may also extend to jewelry (which remains in your Luggage) or other similar things. Consumables (e.g. Medical Supplies) are generally unsuitable to receive Sockets. 

Crystals can be easily inserted into free Sockets at any time. If done during Combat, this costs `1` AP. Once the Crystal is inserted into the Socket, it partly fuses with it, making it difficult to remove later. It takes another Test of one of the Skills named above, at Ob `3`, to remove the Crystal. If failing the Test, you must choose: destroy the Socket and keep the Crystal, or destroy the Crystal and keep the Socket. But if successful, both Crystal and Socket are fine and can be reused at will. 

Also, when inserting a Crystal of Bulk `1` into a Socket, its Bulk becomes irrelevant. Only Crystals whose Bulk is `2+` increase their host Asset's Bulk, by their own Bulk, minus one. 

> Slotting a Crystal of Bulk `1` into a Bulk `3` sword does not change the sword's Bulk. But slotting a Bulk `2` Crystal into the sword raises its Bulk to `4 = 3 (sword's Bulk) + (2 (Crystal's Bulk) - 1 (always))`!

Unless an explicit synergy is noted, only one Socket Effect may modify the same Action, Test or other resolution. If multiple Socket Effects could apply, choose which one to activate, consuming one Charge from the respective Crystal. 

##### Synergies
Crystal synergies add a particular function when two Crystals are either **socketed into the same Asset**, or their **Spells are invoked together**. See also the [catalogue of synergies](#magic-crystal-synergies). 

When activated as Socketed Crystals, the Socket Penalty of both Crystals also activates, if applicable. There are no additional Penalties from the synergy. 

When activated in either configuration, a Charge is always consumed from **both** Crystals.

#### Integrated Crystals
**Integrated Crystals** are components of a larger machine and don't quite follow the same rules. These Crystals mostly serve narrative purposes and allow more fantastical magical phenomena to be reasonably explainable. However, Integrated Crystals **only function in the System** they are integrated into! You cannot remove one from its system, insert it into a Socket and expect it to function the same way. In fact, it won't do anything at all! Integrated Crystals serve the GM, who can use them for world-building purposes. For example, they can keep an air ship aloft, power a robot or heat water so people can enjoy a hot shower. As a GM, be mindful to watch the power-creep this enables. The more powerful and fantastical magical machines should likely be very expensive and difficult to produce, have some significant drawback, or the Crystals they require are exceedingly rare. Of course, this is entirely your call, as is your world. 

When introducing a new magical device using Integrated Crystals, answer the following question:

1. **Purpose**: What specific thing does the Crystal accomplish in its system?

Then, in addition, try to answer at least two of the following questions:

1. **Limitations**: What can the Crystal **not** do? What drawbacks does it cause the system?
2. **Requirements**: What components does the system need to allow the Crystal to function?
3. **Maintenance**: How is the normal function of the system maintained? What does it cost? What happens when the system is damaged, neglected or deprived of resources?

When inventing the narrative function of Integrated Crystals, keep in mind they mostly provide specific magical phenomena, like providing energy, negating gravity, changing temperature and so on. More complex devices with magical cognition generally require [Cerebillium](#cerebillium). Exceptionally powerful devices should typically require [Malevite](#malevite). Of course, you are free to decide on this yourself and make Integrated Crystals capable of anything you need, but then you're on your own to keep consistency in your world. 

### Runes
Shards of [Abyssalite](#abyssalite) can be carved into **Runes**, which allow magic to flow through them in particular ways. Mechanically, they allow the casting of a particular spell of one of the [Schools Of Magic](#list-of-magic-schools), at a constant [Spell Intensity](#spell-intensity-si). 

Due to how Runes are always magically charged, they cannot be in the vicinity of **any other Runes**. This works a bit like how magnets with the same polarity repulse each other, but a lot more dangerous. This condition applies regardless of the type of magic each of the Runes hold. If two Runes are brought to a distance of `10` Fields or less to each other, they begin to glow, hum and rumble, as if to warn their bearers. Should they be brought to a distance of `8` Fields or less to each other, they both discharge the magic they hold and repulse each other. This means anyone immediately nearby suffers `3D6` Bludgeoning Damage. The Runes are flung away from each other far enough to be at least `11` Fields apart. The Runes *may* be **destroyed** in the process. Roll a `D6` for each of the Runes - if the result is a `1` or `2`, the Rune is **destroyed**! 

It may be possible to circumvent this repulsion behavior by placing the Runes in a container made of [Ambersteel](#ambersteel). This requires the container to be of a [Quality Level](./strive-core.md#projects) equal to the highest of the Runes' [Spell Intensity](#spell-intensity-si).

#### Using Runes
To activate a Rune, it must be touched in the right spots and at the right intervals. Mistakes in the procedure can have disastrous results. 

In order to invoke a Rune:
* A [Rune-Using](#rune-using-agiwit) Test will invoke the spell of the Rune as expected. This costs `2` AP. 
* Failure in the Test results in a [Spell-Backfire](#spell-backfire). 
* The user accumulates one third (RD, but to no less than `1`) of the Rune's [Spell Intensity](#spell-intensity-si) as [Arcane Slag](#arcane-overheat--slag). 

#### Creating Runes
It takes great skill to carve Runes, as each Rune's shape and complexity depends in part on the size and shape of the [Abyssalite](#abyssalite) shard. The only way to get it right, is to *feel* the way the Rune must be shaped. Alternatively, the shard can be adjusted to be of equivalent size and shape as another Rune, but this requires considerable effort, as [Abyssalite](#abyssalite) is a brittle material, prone to shattering if too much force is applied. Thus, it must be carefully filed down to size. 

In order to craft a Rune:
* A Rune can only be made to cast one type of magic. So the carver has to pick one of the [Magic Schools](#list-of-magic-schools). 
* The carver has to succeed a [Rune Smithing](#rune-smithing-arcwit) Skill Test. 
  * The maximum Level at which a Rune can be created, depends on the carver's Skill Level. The Level of the Rune dictates the Level of the respective magic it will cast at. 
* After the carving, the Rune must be "primed" by a mage. This requires a success of a Test of the same [School Of Magic](#list-of-magic-schools) as the Rune holds, with Ob equal to the [Spell Intensity](#spell-intensity-si) of the Rune. 

If any of the Tests are not a success, the Rune is botched and the material cannot be used for another attempt. There is no room for mistakes. 

### Magic Scrolls
**Magic Scrolls** allow a single, specific spell to be cast by both mages and non-mages. Once used, the Magic Scroll burns up from the flow of magic and cannot be used again (even if the bearer material is fire-proof). Thus, these are single-use tools. 

Due to how Magic Scrolls are always magically charged, they cannot be in the vicinity of any other Magic Scrolls. This works a bit like how magnets with the same polarity repulse each other, but a lot more dangerous. This condition applies *only* to Magic Scrolls of **same the type of magic**. 

If two Magic Scrolls **of the same type** are brought to a distance of `10` Fields or less to each other, they begin to glow, hum and rumble, as if to warn their bearers. Should they be brought to a distance of `8` Fields or less to each other, they both discharge the magic they hold and repulse each other. This means anyone immediately nearby suffers `3D6` Bludgeoning Damage. The Magic Scrolls are destroyed in the process! 

It may be possible to circumvent this repulsion behavior by placing the Magic Scrolls in a container made of [Ambersteel](#ambersteel). This requires the container to be of a [Quality Level](./strive-core.md#projects) equal to the highest of the Magic Scrolls' [Spell Intensity](#spell-intensity-si).

#### Using Magic Scrolls
In order to invoke a Magic Scroll:
* One must unfurl and hold it plainly in the direction the spell is to be cast, then trace the painted symbol on the Magic Scroll to "agitate" the primed magic. This costs `2` AP. 
* This causes no [Arcane Overheat](#arcane-overheat--slag), but the Magic Scroll is immediately destroyed upon use. It burns up magically (even if the material itself is fire-proof). 

#### Creating Magic Scrolls
In order to create a Magic Scroll:
* Work-Rate: `4 / QoD`, PI: `24`
* Powdered [Abyssalite](#abyssalite) must be painted onto the parchment, paper or other such material, in a shape specific to the magic spell the Magic Scroll will be able to cast. 
  * This requires a success of an [Artistry](./strive-core.md#artistry-agiawar) or [Artificing](#artificing-arcwit) Test, at Ob equal to the intended [Spell Intensity](#spell-intensity-si) of the Magic Scroll. 
* Then, the Magic Scroll must be "primed" by a mage. This requires a success of a Test of the same [School Of Magic](#list-of-magic-schools) as the Magic Scroll holds, with Ob equal to the [Spell Intensity](#spell-intensity-si) of the Magic Scroll. 

If any of the Tests are not a success, the Magic Scroll is botched and the material cannot be used for another attempt. There is no room for mistakes. 

### Malevite
Also known as blood jewel, Malevite is an entirely artificial material, made from the blood of mages or magical creatures, by use of great pressure, a constant arcanic charge and much patience. The more blood it is infused with, the purer the color and more powerful the artifact. 

A blood jewel is a perfectly smooth sphere, with coloration ranging from a foggy and muddy black, to a swirly crimson or at its purest, to a radiant crimson.

Once formed, a Malevite orb cannot be infused further. It rejects any more blood. 

Destroying such an artifact is not an easy feat. It requires a spike of pure [Ambersteel](#ambersteel) driven through it with great force. Doing so *may* tear a temporary hole in the fabric of reality. Also, when destroyed, the Malevite Orb de-compresses, releasing the blood it was made from in a spectacular hurricane of crimson. 

A Malevite orb is an artifact of very great power that can change the laws of physics and warp reality around it. To direct this power, requires an [Arcane Engine](#arcane-engine), wherein the orb functions like a super-charged battery. To build such a device requires a deep understanding of the arcane. 

There are four Quality Levels. Impure Malevite has side-effects and is not nearly as powerful as a purer blood jewel. 

Crafting: Work-Rate: `3 / QoD`, PI: `50`, Ob: `+1`, requires:
* A lot of Abyssalite-infused blood
* An additional `3`, `9`, `27` or `81` Bulk of [Abyssalite](#abyssalite) (graded per purity level)

| Quality | Description | Side-Effects |
| ------- | ----------- | ------------ |
| Foggy   | Contains a single spell, at `SI 10`, which can only be controlled with an [Arcane Engine](#arcane-engine). | 5 |
| Murky   | Contains up to two spells, at `SI 30`, which can only be controlled with an [Arcane Engine](#arcane-engine). | 4 |
| Swirly  | Contains a weak reality-altering power, which can only be controlled with an [Arcane Engine](#arcane-engine). Can be almost anything, within reason. Things such as a low gravity field, anti-magic field, constant fog-emitter, elemental spewer and similar. | 3 |
| Pure    | Contains a reality-altering power. Practically anything is possible. The crowning achievement the power hungry and the insane. The closest you can get to god-hood. Requires no [Arcane Engine](#arcane-engine). It has transcended the need for such a paltry shackle. | 0 |

#### Malevite Side-Effects
All of the following is kept vague, because it would be hard to list all possible combinations in a way that makes sense while remaining concise. See the following as inspiration for the GM, who will finalize the side-effects. 

Side-effects (`2D6`):

| Roll | 1 Gravity               | 2 Time                   | 3 Souls                  | 4 Elemental              | 5 Psychic                | 6 Alteration             |
| ---- | ----------------------- | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ |
| 1    | High Gravity            | Slowed                   | Evicted                  | Acid                     | Terror                   | Create mutations         |
| 2    | Low Gravity             | Accelerated              | Attracted                | Frost                    | Confusion                | Restore purity           |
| 3    | Sideways Gravity        | Repeating                | Bound                    | Lightning                | Madness                  | Imbue with magic         |
| 4    | Attraction (Black-Hole) | Jumping forward          | Switched                 | Fire                     | Clairvoyance             | Nullify magic            |
| 5    | Repulsion               | Jumping backward         | Duplicated               | Light                    | Emotional cleansing      | Remove magic             |
| 6    | Anti-Gravity            | From alternate dimension | Burned                   | Sound                    | Pacified                 | Alter shape              |

Area of Effect (`1D4`): 

1. radius
2. wall
3. cone
4. line

Distance/radius: `3D20` Fields

Trigger (`1D6`):

1. Constant (no trigger, always active)
2. Periodic
   1. `1D4`: 1: Minutes, 2: Hours, 3: Days, 4: Weeks
   2. `1D100`: how many of the above
3. Vicinity `3D10` Field AoE radius
4. Sound `1D4`: 1: Perfectly still, 2: Quiet, 3: Loud, 4: Deafening
5. Light `1D4`: 1: Perfectly dark, 2: Dim, 3: Bright, 4: Blinding
6. Blood

### Memorum
A unique material, grown by a very specific family of fungus that thrives only in the deepest recesses of the world. 

It has found practical use as a means of preserving the immaterial - thoughts, emotions, [Magic Echoes](#magic-echoes) and even raw knowledge. 

### Magical Assets
Every mundane object can be turned into a magical wonder. They can take any form, and their magic may be arbitrarily complex. Magical Assets all work the same way - using modular building blocks called Magic Traits, whose combination allows an interpretation of the magic's actual effects. These rules are deliberately kept light, with room for interpretation, so that the GM has to adjudicate. This way, Magical Assets are very flexible. You can define your own, simply by combining Magic Traits. Even contradictory Traits may be possible, with some creative interpretation. 

All Magical Assets follow the same basic structure:
1. A mundane [Medium](#magic-asset-medium) becomes the carrier of a magical enchantment. 
2. One or more [Targets](#magic-asset-target) determine who or what gets affected. 
3. One or more [Triggers](#magic-asset-trigger) determine how the magic is activated. 
4. One or more [Magic Effects](#magic-asset-effect) determine the type and magnitude of the magic. 
   1. The [SI](#spell-intensity-si) of a charge determines the magnitude of the magical effect. For example, at SI `1` [Pyromancy](#pyromancy-arcarc), this results in a small candle flame, SI `3` in a roaring fire and SI `5+` in a radiant inferno. 
5. One or more [Manifestations](#magic-asset-manifestation) determine what form the effect takes on, once activated. 
6. A single [Duration](#magic-asset-duration) determines the longevity of the effect. 

Creation of a Magical Asset is primarily handled through [Artificing](#artificing-arcwit), but also requires other Magic Schools, based on the respectively chosen magics:
1. An Artificing [Project](./strive-core.md#projects) prepares the Magical Asset. 
   1. The [Quality](./strive-core.md#projects) achieved dictates fundamental aspects of the Magical Asset. 
2. A separate Test of each required Magic School charges its respective magical effects. 
   1. Failing one of the Tests results in only the respective magic not working. This means it is possible to partially charge a Magical Asset! 

#### Magic Asset Medium
A mundane Medium, such as a bottle, stone, ring, sword, cloak, etc. Anything will work. 

#### Magic Asset Target
Determines what gets affected by the magic, once activated. 

| Target         | Description                                                 |
| -------------- | ----------------------------------------------------------- |
| Area           | Affects everything in an area.                              |
| Creature       | Affects only one or more creatures, specific or in general. |
| Material       | Affects only specific materials or elements.                |
| Medium         | Affects the Medium, only.                                   |
| Object         | Affects only one or more objects, specific or in general.   |
| Wielder        | Affects only who wields the Medium.                         |

#### Magic Asset Trigger
Determines what activates the magic. 

| Trigger                 | Description                                  |
| ----------------------- | -------------------------------------------- |
| Command                 | Activates when a specific command is given.  |
| Contact                 | Activates when it comes in contact with a specific substance. |
| Environmental Condition | Activates when exposed to the right environmental conditions. |
| Health State            | Activates when it detects a particular health state change, such as low HP, an Injury, death, or similar. |
| Immediate               | Activates as soon as the magic is charged. |
| Impact                  | Activates when sufficient force is applied. |
| Manual                  | Activates when manually interacted with. |
| Proximity               | Activates when in proximity to something else. |
| Time                    | Activates when a certain amount of time has elapsed. |

#### Magic Asset Effect
Determines the type of magic effect. This is where the actual [Schools of Magic](#list-of-magic-schools) come into play. Through them, you can define the magic's behavior. 

#### Magic Asset Manifestation
Determines the shape and volume affected. 

| Manifestation   | Description                                              |
| --------------- | -------------------------------------------------------- |
| Beam            | An up to `Q * 2` Squares long AoE line.                  |
| Cone            | An up to `Q` Squares long AoE cone.                      |
| Sphere          | An up to `Q` Squares AoE diameter shape.                 |
| Surface         | An up to `Q * 2` Squares large surface, overlaid ontop of another surface. |
| Projectile      | A projectile that can be shot up to `Q * 2` Squares far. Its size is determined by the respective magic's SI. |


| Gas             | An up to `Q` Squares AoE diameter gas.                   |
| Solid           | An up to `Q` Squares large solid.                        |
#### Magic Asset Duration
Determines how long the magic lasts, once activated. 

| Duration        | Description                                  |
| --------------- | -------------------------------------------- |
| Instant         | Lasts only momentarily.                      |
| Sustained       | Lasts indefinitely.                          |
| Temporary       | Lasts one or more Turns or Rounds.           |
| Until Triggered | Lasts until triggered again.                 |

## Magic Momentum Actions
These magic-themed Momentum Actions complement the [Core Momentum Actions](./strive-core.md#momentum-actions). 

| Heroic Act <br><img src="../../img/heroic-acts.svg" width="64px" height="64px"></img> | Heroic Act Momentum Shift | Heroic Act Description | Desperate Measure Description | Desperate Measure Momentum Shift | Desperate Measure <br><img src="../../img/desperate-measures.svg" width="64px" height="64px"></img> |
| ------------------------------------------------------------------------------------- | ------------------------- | ---------------------- | ----------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------- |
| Cool Down <br><img src="../../img/heroic-acts.svg" width="64px" height="64px"></img> | `-15` | Reduces a single PC's Arcane Overheat and Slag by `4` points, each. | Convert up to `10` points of a single PC's current Arcane Slag into `N * 3` Burning Damage to all foes around them, in a `2` Field radius. The Slag is then removed. The PC suffers `1` point of Burning Damage for each removed Slag point. | `+15` | Eruption <br><img src="../../img/desperate-measures.svg" width="64px" height="64px"></img> |
| Tempered Arcane Overdrive <br><img src="../../img/heroic-acts.svg" width="64px" height="64px"></img> | `-30` | A single PC mage's spells are `+2` SI stronger, and generate no Arcane Slag, for `1` Round! | A single PC mage's spells are `+3` SI stronger, and generate neither Arcane Overheat nor Slag, for `2` Rounds! However, after those Rounds have passed, the mage always suffers `1D10 + 3` Arcane Slag (Combat ending early **doesn't** prevent this)! | `+30` | Strained Arcane Overdrive <br><img src="../../img/desperate-measures.svg" width="64px" height="64px"></img> |
| Spellbreaker <br><img src="../../img/heroic-acts.svg" width="64px" height="64px"></img> | `-20` | A chosen single PC mage may now [Negate Spells](#magic-negation) cast within `10` Fields of them without suffering any Arcane Slag or Overheat, for `2` Rounds! Note the mage *does* still suffer the Damage. | All Spells cast within `10` Fields of a chosen single PC now **always target that PC**, regardless of whether they normally couldn't. Beneficial Spells (e.g. healing) gain `+1` SI, while detrimental Spells (e.g. Damage) lose `-1` SI. This effect lasts `2` Rounds. | `+15` | Arcane Lightning Rod <br><img src="../../img/desperate-measures.svg" width="64px" height="64px"></img> |
| Heat Reflector <br><img src="../../img/heroic-acts.svg" width="64px" height="64px"></img> | `-15` | Until the end of Combat, whenever a foe inflicts Arcane Overheat or Arcane Slag as a result from their Actions, Reactions and Passives on a chosen single PC, reflect half (RU) of it to the foe, which the PC doesn't suffer. | Until the end of Combat, whenever a foe inflicts Arcane Overheat or Arcane Slag on a chosen single PC, as a result from their Actions, Reactions and Passives, they suffer `+1` of each, but then double the amount of Arcane Slag and Overheat is also dealt to the foe. | `+20` | Arcane Reprisal <br><img src="../../img/desperate-measures.svg" width="64px" height="64px"></img> |
| Perfect Spell <br><img src="../../img/heroic-acts.svg" width="64px" height="64px"></img> | `-25` | A single chosen PC mage's next Spell automatically succeeds and cannot [Backfire](#spell-backfire)! However, they do still suffer Arcane Slag and Overheat from it. | For `1` Round, a single chosen enemy mage's Spells may additionally [Backfire](#spell-backfire), regardless of their Test result. Roll `1D6`: on a Miss, a Backfire occurs, on a Hit, no Backfire occurs. Note these Backfires are additional effects, that trigger *after* the Spell's normal resolution. Yes, this may in fact also result in a double Backfire! | `+30` | Negative Feedback <br><img src="../../img/desperate-measures.svg" width="64px" height="64px"></img> |
| Backfire Dodger <br><img src="../../img/heroic-acts.svg" width="64px" height="64px"></img> | `-15` | The current or next Spell-Backfire of a chosen PC mage is re-directed onto a willing ally, who suffers it at `-2` SI (reduced to no less than `1` SI). | The current or next Spell-Backfire of a chosen PC mage is duplicated onto a chosen enemy, who also suffers it, and at `+2` SI. | `+20` | You Should See The Other Guy <br><img src="../../img/desperate-measures.svg" width="64px" height="64px"></img> |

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

# Appendix
The appendix contains important and less important lists, for reference only when needed. 

## Character Creation
Character creation is now supplemented by a step to determine your Character's [Arcane Overheat thresholds](#arcane-overheat--slag). 

### Determine Abilities
Supplements to abilities in Character creation. 

#### Choosing Attributes
There are two methods for determining your Character's Attributes: manual and semi-random. 

You'll have to decide on whether your Character will be a mage or not. Mages have the new, 6th Attribute to spend points on, so this decision can affect your Character's initial overall competence. 

Please keep in mind the values here are representative for an ordinary human about to enter an adventuring life. Other species may have modifiers on their Attributes, making them better or worse in some of them. But that depends on the world your GM is running. 

This section replaces its core rule counter-part. 

##### Manual Attribute Assignment
1. Decide if you want to play a mage.
   1. As a mage, you **must** put at least `1` point into Arcana.
   2. As a non-mage, you **may not** put *any* points into Arcana.
2. The rest of the procedure follows the same steps as outlined in the [Core rules](./strive-core.md#manual-attribute-assignment), starting from step `1` therein. 

##### Semi-Random Attribute Assignment
1. Decide if you want to play a mage.
   1. As a mage, roll `6D4` and **include** Arcana in the following steps. 
   2. As a non-mage, roll `5D4` and **exclude** Arcana in the following steps. 
2. The rest of the procedure follows the same steps as outlined in the [Core rules](./strive-core.md#semi-random-attribute-assignment), starting from step `2` therein. 

#### Choosing Skills
If playing a **mage**, keep in mind you need to have at least Level `1` in a [Magic School Skill](#magic-school--school---attribute-) to be able to cast magic. You are also advised to have your strongest magic be at least Level `3` or `4`, to be able to reliably use it. 

## Assets Appendix
The following list does not and cannot aim to be a complete listing of all possible Assets in game. Adding new Assets as necessary will have to be done by the GM. 

### General Assets
The following is a non-exhaustive list of general Assets. Just because an Asset you're looking for isn't listed here, doesn't mean it cannot exist! You are encouraged to think creatively and [Invent](./strive-core.md#invention-projects) your own!

See also the [Core rule's Asset appendix](./strive-core.md#assets-appendix). 

| Name                     | Bulk | Max. Stack Size | Work-Rate / PI / Ob   | Description                                                              |
| ------------------------ | ---- | --------------- | --------------------- | ------------------------------------------------------------------------ |
| Acid Arrows              | 1    | 20              | `4 / QoD` / `18`      | Ammunition for a bow that deals `Q * 2` additional points of Acid damge. A small acid-filled vial tips these arrows, ready to burst upon impact. |
| Acid Bomb                | 1    | 3               | `4 / QoD` / `18`      | A small fragile shell with two compartments, filled with two liquids which, when they combine, act as a powerful acid. When shattered, deals `QD6 Acid` Damage to whatever it hits. |
| Arrows                   | 1    | 20              | `4 / QoD` / `8`       | Ammunition for a bow. |
| Blackpowder Bomb         | 1    | 2               | `3 / QoD` / `18` / +1 | A small iron-shelled bomb, filled with blackpowder. A short fuse sticks out and must be lit to set it off. Once lit, the bomb will detonate after `3` Turns. Deals `QD4 Bludgeoning + QD4 Burning` Damage to anyone in a `2` Square AoE radius. |
| Bolts                    | 1    | 20              | `4 / QoD` / `8`       | Ammunition for a crossbow. |
| Calming Tea              | 1    | 3               | `3 / QoD` / `8`       | This herbal tea has the ability to calm nerves. Removes [Berserk](./strive-core.md#berserk), [Jealous](./strive-core.md#jealous) and [Terrified](./strive-core.md#terrified). Best enjoyed steaming hot, but not necessarily. |
| Clothing                 | 1    | 2               | `2 / QoD` / `12`      | A full set of clothes, head to toe. |
| Death Fog                | 1    | 1               | `2 / QoD` / `30` / +1 | An extremely rare and deadly gas. Once exposed to air, covers an area of `Q * 2` Fields in impenetrable, eerily glowing, blue fog. Deals `QD10 + 10` Pure Damage to all **organic** things it touches, per tick. Metal and mineral are unaffected, while plant and flesh are struck from existence. |
| Dragon's Breath Potion   | 1    | 3               | `3 / QoD` / `18`      | Upon drinking this potion, the orange liquid combines with the stomach acid and bursts out of the drinker's throat, igniting and thus causing them to spew fire! Causes `5 - Q Burning` Damage to the user and `Q * 3 Burning` Damage in a `Q` Field AoE cone in front of the user. |
| Explosive Arrows         | 1    | 10              | `4 / QoD` / `24`      | Ammunition for a bow that deal `1D4 Bludgeoning + (1D4 + Q) Burning` Damage. |
| Fire Pot (Potion)        | 1    | 3               | `3 / QoD` / `18`      | An ancient recipe, this concoction bursts into flame when exposed to air for several seconds. It causes severe burns for `QD6 Burning` Damage in a `2` Field AoE adius. Consumed on use. |
| Illusionist's Powder     | 1    | 2               | `3 / QoD` / `24`      | A small amount of weakly iridescently shimmering powder. When scattered, the dust remains suspended in mid-air and settles in an image of the making alchemist's choosing, which at a distance can seem perfectly real. It takes a successful Test at Ob `Q + 1` to see through the ruse. This image lasts `QD10` minutes. |
| Invigorating Potion      | 1    | 3               | `3 / QoD` / `18`      | The drinker of this potion feels refreshed and invigorated! Increases [Stamina](./strive-core.md#stamina--strain) by `Q` and clears the [Exhausted](./strive-core.md#exhausted) condition. Beware this potion can only be safely imbibed twice in a `24` hour cycle. If drunk more, roll a `D6`. If it is a Hit, you're in luck! But if not, you instead suffer `+1` [Strain](./strive-core.md#stamina--strain). |
| Jewelry                  | 1    | 2               | `2 / QoD` / `18`      | Precious apparel. |
| Keg Of Alcohol           | 2    | 1               | `2 / QoD` / `12`      | A keg of alcohol. Highly flammable. If set fire to, will explode in a small torrent of flame, dealing `Q * 3` Burning Damage to all in a `2` Field AoE radius. |
| Laudanum Potion          | 1    | 2               | `4 / QoD` / `12`      | This wonderous substance can quell pain and calm nerves within seconds. Also effective against diarrhea. Upon imbibing, sets one Active [Injury](./strive-core.md#injury) to Treated. After `24` hours, the [Injury](./strive-core.md#injury) is set back to Active, even if it was also properly Treated in the meantime. Also, must succeed a [Self-Control](./strive-core.md#self-control-toughwit) Test at Ob `3`, or else become [Addicted](./strive-core.md#drug-addicted) to the stuff. |
| Love Potion              | 1    | 2               | `4 / QoD` / `24` / +1 | Anyone drinking this potion will become virtually irresistible to anyone close enough to smell their air. Victims have to succeed a [Self-Control](./strive-core.md#self-control-toughwit) Test at Ob `Q` or else feel **very strongly compelled** to fulfill the user's every wish and desire (provided this wouldn't obviously cause harm to the victim). |
| Magic Recorder           | 1    | 3               | `2 / QoD` / `24`      | A small spherical device, made from various metals with intricate patterns on its surface. This device can capture [Magic Echoes](#magic-echoes) and record magic as it is being cast. Also captures fragments of thoughts from its bearer while it is active. |
| Night-Eye Potion         | 1    | 3               | `4 / QoD` / `18`      | Grants the ability to see reasonably well under low-light conditions, up to `Q * 3` Fields around them, for an hour. Beware that under the influence of this potion, exposure to bright light is extremely difficult to endure and will cause `-1` [Stamina](./strive-core.md#stamina--strain) for every **minute** of exposure. |
| Paralyzing Poison        | 1    | 2               | `3 / QoD` / `24`      | Causes a victim's muscles to seize up. They suffer `-1` AP each Turn and are forced to move sluggishly, at only half their usual movement speed. If this poison is suffered twice, the victim seizes up completely and is unable to move, at all. This poison can be resisted once upon suffering it, with [Toughness](./strive-core.md#toughness-tough), at Ob `Q`. If unsuccessful, the effect will last `Q` hours. |
| Poison Arrows            | 1    | 20              | `4 / QoD` / `18`      | Ammunition for a bow that deals `Q * 2` additional points of Poison damge. A small poison-filled vial tips these arrows, ready to burst upon impact. |
| Poison Resistance Potion | 1    | 2               | `4 / QoD` / `18`      | Once imbibed, reduces all incurred poison Damage by `Q * 2`, for up to `Q` hours. |
| Sleeping Poison          | 1    | 3               | `3 / QoD` / `18` / +1 | Causes a victim to feel incredibly sleepy. Unless they succeed a [Self-Control](./strive-core.md#self-control-toughwit) Test at Ob `Q`, they will fall asleep the first chance they get. They cannot be woken from this state for at least `6` hours, except through the use of harmful force. |
| Smoke Bomb               | 1    | 3               | `4 / QoD` / `12`      | A small fragile shell, filled with a very fine powder which when broken causes an area in a `Q` Field AoE radius to be covered in smoke. It is impossible to see through and ranged Attacks within or through the smoke-covered area suffer `+2` Ob. Victims caught in the smoke may be forced to cough. The smoke lasts `6` Turns or `30` seconds. |
| Throwing Blade           | 1    | 6               | `3 / QoD` / `18`      | A small weighted blade, like a knife or star, well suited to being thrown. Can be used in melee and acts like a [Dagger](#light-blade), but with a penalty of `-2D` to Attack and Defense. `+1D` when [Thrown](./strive-core.md#throwing) for a ranged Attack. <br> `≤ 1`: `4 + Str` Piercing <br> `= 2`: `6 + Str` Piercing <br> `≥ 3`: `8 + Str` Piercing |
| Tools                    | 1    | 2               | `3 / QoD` / `18`      | Various metal-made, proper tools. |
| Trap: Acid               | 1    | 3               | `3 / QoD` / `18`      | A small metal frame with a central pressure pad which, when stepped on, sprays acid upwards at the victim. Causes `(Q * 2) + 6` Acid Damage. |
| Trap: Bear               | 1    | 3               | `3 / QoD` / `18`      | A metal-jawed trap, capable of breaking bone and flesh. Deals `Q * 2` Bludgeoning and `Q * 2` Piercing Damage. Causes [Rooted](./strive-core.md#rooted) in the victim, which costs `3` AP to clear. |
| Trap: Cage/Net           | 1    | 1               | `3 / QoD` / `18`      | When tripped, a cage springs up around, or a net pulls up over the victim. They are trapped within until they can manage to free themselves. `Q` equals the Ob for Tests to cut or break the cage or net. |
| Trap: Powder             | 1    | 3               | `3 / QoD` / `18`      | When tripped, coughs up a cloud of powder in a up to `Q` Field radius, which will impede all vision through it at a Ob `+2` penalty. The powder may also be flammable, poisonous or Illusionist's Powder. |
| Trap: Rune/Scroll        | 1    | 3               | `3 / QoD` / `18`      | When tripped, a complex mechanism pours vial of mage blood onto the Rune or Scroll, in precise intervals to agitate the magic within. |
| Trap: Shooter            | 1    | 3               | `3 / QoD` / `18`      | A crossbow or firearm is wired to shoot in a set direction by a careless trespasser. The bolt or bullet will travel up to `20` Fields far and deal `Q * 3` Piercing Damage. May also shoot poison darts or other types of ammo. |
| Trap: Windfist           | 1    | 2               | `3 / QoD` / `18`      | A pressure plate or wire opens the seal on a pressurized container. The escaping gas hits the victim with an enormous force, throwing them `Q * 2` Fields far. |

### Armor

#### Armor Traits
Additions to the [Core Armor Traits](./strive-core.md#armor-traits).

| Armor Trait            | Description                                                                                   | 
| ---------------------- | --------------------------------------------------------------------------------------------- |
| **Ambersteel**         | Bonus protection against magic. `+Q` Ob for the Attacker and reduces Damage by `Q * 2` from a magic source. |

#### Light Armor
A set of light armor that doesn't impede the wearer much. Example: cloth armor like a gambeson. Might also be leather armor, if the leather comes from a creature whose skin is particularly tough and well suited to being used as armor. 

Offers the best Bludgeoning protection, while virtually no Slashing protection. 

* `+1` [Strain](./strive-core.md#stamina--strain) while worn. 
* Bulk: `2`
* Work-Rate: `3 / QoD`, PI: `18`

| Protections          | Unthreatened | Flanked | Surrounded | 
| -------------------- | ------------ | ------- | ---------- | 
| **Slashing**         | 3            | 2       | 0          | 
| **Piercing**         | 5            | 3       | 0          | 
| **Bludgeoning**      | 7            | 4       | 0          | 
| **Acid**             | 4            | 2       | 0          | 

#### Medium Armor
A set of medium armor with a good balance of protection and encumbrance. Example: full chain mail armor, with or without a helmet. 

Offers excellent Slashing protection, but little else. 

* `+3` [Strain](./strive-core.md#stamina--strain) while worn. 
* `+1` [Stability](./strive-core.md#stability-stabil) while worn.
* `-1D` to [Stealth](./strive-core.md#stealth-agiawar) while worn. 
* Bulk: `3`
* Work-Rate: `2 / QoD`, PI: `24`

| Protections          | Unthreatened | Flanked | Surrounded | 
| -------------------- | ------------ | ------- | ---------- | 
| **Slashing**         | 8            | 4       | 0          | 
| **Piercing**         | 4            | 2       | 0          | 
| **Bludgeoning**      | 4            | 2       | 0          | 
| **Acid**             | 4            | 2       | 0          | 
| **Electrical**       | 6            | 3       | 0          |

#### Heavy Armor
A set of heavy armor with excellent protection, at the cost of encumbering the wearer greatly. Example: full plate armor. 

Offers the best all-round protection, but has a particular weakness with Bludgeoning Damage - an armour's joints are its weakness and can deform when struck with force. 

* `+5` [Strain](./strive-core.md#stamina--strain) while worn.
* `+2` [Stability](./strive-core.md#stability-stabil) while worn.
* `-2D` to [Stealth](./strive-core.md#stealth-agiawar) while worn. 
* Bulk: `4`
* Work-Rate: `2 / QoD`, PI: `24`

| Protections          | Unthreatened | Flanked | Surrounded | 
| -------------------- | ------------ | ------- | ---------- | 
| **Slashing**         | 8            | 4       | 0          | 
| **Piercing**         | 8            | 4       | 0          | 
| **Bludgeoning**      | 4            | 2       | 0          | 
| **Acid**             | 6            | 3       | 0          | 
| **Electrical**       | 6            | 3       | 0          | 

### Shield Types
Shields are Assets that provide passive bonuses to Defense against melee and ranged Attacks and require one free hand to use. This implies they cannot be used at the same time as a two-handed weapon (unless of course if you have more than two hands). 

Shields can only be used in Defense Tests via the [Shield](./strive-core.md#shield-strtough) Skill.

#### Shield Traits
Additions to the [Core Shield Traits](./strive-core.md#shield-traits). 

| Shield Trait           | Description                                                                                   | 
| ---------------------- | --------------------------------------------------------------------------------------------- |
| **Ambersteel**         | Bonus protection against magic. `+Q` Ob for the Attacker and reduces Damage by `Q * 2` from a magic source. |

#### Light Shield
A small round or oblong shield commonly held as far from the body as possible, to deflect small or stabbing weapons with ease. Helps only little against heavy blows and don't expect to deflect arrows with this, either. 

* `+1` [Strain](./strive-core.md#stamina--strain) while wielded. 
* Bulk: `1`
* Work-Rate: `3 / QoD`, PI: `12`

| Unthreatened           | Flanked           | Surrounded           |
| ---------------------- | ----------------- | -------------------- |
| `+1D` for any Melee Defense and `+1` [Edge](./strive-core.md#edge) against Melee Piercing Attacks. | `+1D` for Melee Defense. |  |

#### Medium Shield
A medium-sized, round or kite-shaped shield made from tough wood and leather or metal, which offers good protection against most Attacks, but also encumbering the wielder significantly. 

* `+3` [Strain](./strive-core.md#stamina--strain) while wielded. 
* `+1` [Stability](./strive-core.md#stability-stabil) while wielded.
* Bulk: `2`
* Work-Rate: `2 / QoD`, PI: `12`

| Unthreatened           | Flanked           | Surrounded           |
| ---------------------- | ----------------- | -------------------- |
| `+1` [Edge](./strive-core.md#edge) for any Defense. | `+1D` for any Defense. |  |

#### Heavy Shield
A large, kite-shaped or rectangular shield, which can protect every part of the fighter, from the shoulder down to the feet and can passively help defend adjacent allies, but also encumbers the wielder greatly. 

* `+4` [Strain](./strive-core.md#stamina--strain) while wielded.
* `+2` [Stability](./strive-core.md#stability-stabil) while wielded.
* Bulk: `4`
* Work-Rate: `2 / QoD`, PI: `18`

| Unthreatened           | Flanked           | Surrounded           |
| ---------------------- | ----------------- | -------------------- |
| `+1` [Edge](./strive-core.md#edge) for any Defense. | `+1D` for any Defense. |  |
| `+1D` for any adjacent ally's Defense, but only if the enemy is adjacent both to you and your ally. <br> May stack with the same Boon from adjacent allies. | `+1D` for any adjacent ally's Defense, but only if the enemy is adjacent both to you and your ally. <br> May stack with the same Boon from adjacent allies. |  |

### Weapon Families
Following are fantasy-themed [Weapon-Families](./strive-core.md#weapon-family). These are broad abstractions for that kind of weapon. For example "Axe" makes no distinction between a hatchet or a huge double-bladed axe. 

#### Axe
One and two-handed axes. See also its corresponding [Skill](#weapon-axe-strstr).

* [Melee](./strive-core.md#foundational-weapon-traits)
* Bulk: `2`
* Work-Rate: `3 / QoD`, PI: `12`

#### Chained Blade 
An exotic weighted, down-angled blade, perfect for throwing and connected to a very light chain or rope, for easy retrieval. Such a weapon requires masterful precision and rewards its user with great versatility. See also its corresponding [Skill](#weapon-chained-blade-agiagi).

Requires knowing [Acrobatics](#acrobatics-agistr) and [Throwing](./strive-core.md#throwing), each at Level `3+`. 

* [Melee](./strive-core.md#foundational-weapon-traits), [Ranged (max. 8)](./strive-core.md#foundational-weapon-traits), [Prefer Range](./strive-core.md#foundational-weapon-traits)
* Work-Rate: `2 / QoD`, PI: `18`

#### Crusher
Small bludgeoning weapons. Examples: any improvised weapon, any club, any mace. See also its corresponding [Skill](#weapon-crusher-strtough).

* [Melee](./strive-core.md#foundational-weapon-traits)
* Work-Rate: `3 / QoD`, PI: `18`

#### Light Blade
Any short and/or light blade, such as daggers and one-handed swords. See also its corresponding [Skill](#weapon-light-blade-agistr).

* [Melee](./strive-core.md#foundational-weapon-traits)
* Work-Rate: `2 / QoD`, PI: `18`

#### Long Blade
Any long and heavier blade, such as longswords and great-swords. See also its corresponding [Skill](#weapon-long-blade-agistr).

* [Melee](./strive-core.md#foundational-weapon-traits), [Long Reach](./strive-core.md#general-weapon-traits)
* Work-Rate: `2 / QoD`, PI: `18`

#### Polearm
Polearms and spears. Examples: boar-spear, halberd, bardiche, poleaxe. See also its corresponding [Skill](#weapon-polearm-strtough).

* [Melee](./strive-core.md#foundational-weapon-traits), [Long Reach](./strive-core.md#general-weapon-traits), [Prefer Range](./strive-core.md#general-weapon-traits)
* Work-Rate: `2 / QoD`, PI: `18`

#### Short-Bow
A short distance ranged weapon, shooting arrows. See also its corresponding [Skill](#weapon-short-bow-agiawar).

* [Ranged (10 DI)](./strive-core.md#foundational-weapon-traits), [Range Only](./strive-core.md#general-weapon-traits)
* Work-Rate: `3 / QoD`, PI: `12`

#### Longbow
A long distance ranged weapon, shooting arrows. See also its corresponding [Skill](#weapon-longbow-awarstr).

* [Ranged (20 DI)](./strive-core.md#foundational-weapon-traits), [Range Only](./strive-core.md#general-weapon-traits)
* Work-Rate: `3 / QoD`, PI: `12`

#### Crossbow
A deadly medium distance ranged weapon, shooting bolts. Beware its slow reload. See also its corresponding [Skill](#weapon-crossbow-awarawar).

* [Ranged (15 DI)](./strive-core.md#foundational-weapon-traits), [Prefer Range](./strive-core.md#general-weapon-traits), [Slow Reload](./strive-core.md#general-weapon-traits)
* Work-Rate: `2 / QoD`, PI: `12`

#### Firearm
A very deadly short to medium distance ranged weapon, shooting small metal balls that are partially able to penetrate armor. Beware its slow reload. See also its corresponding [Skill](#weapon-firearm-awartough).

* [Ranged (10 DI)](./strive-core.md#foundational-weapon-traits), [Prefer Range](./strive-core.md#general-weapon-traits), [Very Slow Reload](./strive-core.md#general-weapon-traits)
* Work-Rate: `3 / QoD`, PI: `18`

### Weapon Traits
Additions to the [Core Weapon Traits](./strive-core.md#weapon-traits). 

| weapon Trait           | Description                                                                                   | 
| ---------------------- | --------------------------------------------------------------------------------------------- |
| **Ambersteel-Forged**  | Attacks deal an additional `Q * 2` Pure Damage against mages and magical creatures.           |

### Magical Assets
These are the system-defined magic Assets. The list is non-exhaustive and you are encouraged to come up with your own additions! These things are craftable only with the GM's permission! 

| Name                      | Bulk | Max. Stack Size | Description                                                              | Ingredients | PI  | Work-Rate  | Crafting Ob |
| ------------------------- | ---- | --------------- | ------------------------------------------------------------------------ | ----------- | --- | ---------- | ----------- |
| **Anchor-Wax**            | 1    | 3               | A special sealing wax that prevents someone from breaking the seal, unless they trace a particular symbol on it or speak a particular phrase. | Anchorite; Memorite; Beeswax; [Artificing](#artificing-arcwit). | 12 | `4 / QoD` |  |
| **Cloak of Concealment**  | 1    | 1               | Renders the wearer invisible. | Warpite; Must be imbued with [Illusion](#illusion-arcawar) and [Divination](#divination-arcwit) magic. | 20 | `1 / QoD` | 3 |
| **Demon's Tongue**        | 1    | 1               | A trophy taken from a demon. When dipped in fresh blood, begins to burn with unholy fire, causing `5` Pure Damage upon touch, and then extinguishing. | May be obtained as a trophy from a dead [demon](#demons). |  |  |  |
| **Executioner's Coin**    | 1    | 3               | When placed on a corpse's tongue, its face warps to show the means by which the creature died. | Gravestone; Maroonite; [Soul-Binding](#soul-binding-arctough) magic. | 30 | `3 / QoD` |  |
| **Invisible Ink**         | 1    | 3               | A small inkwell containing ink that produces invisible writing. The writing becomes visible only when someone speaks a designated password while holding the parchment. | Lumenite; Memorite; any ink; [Illusion](#illusion-arcawar) magic. | 24 | `2 / QoD` |  |
| **Linguist Trumpet**      | 1    | 1               | Allows the wielder to speak and understand any language. | Aeronite; Must be imbued with [Telepathy](#telepathy-arcwit) magic. | 30 | `1 / QoD` |  |
| **Locking Nail**          | 1    | 3               | An iron nail that can be hammered into a door. While it remains in place, the door cannot be opened by its normal mechanisms, regardless of whether it is unlocked and unblocked. The door can still be destroyed or removed from its hinges. Removing the nail ends the effect. | Anchorite; Iron nail; [Artificing](#artificing-arcwit) magic. | 18 | `3 / QoD` |  |
| **Mind Scrounger**        | 2    | 2               | Like a crown, this many-pronged metal circlet is to be worn on the head. Its prongs dig into the scalp and project the thoughts of the wearer into a visible hologram a short distance ahead of them. Can also be used on the deceased, as long as the brain remains intact. | Memorite and Gravestone; Requires some crown-shaped object with small prongs that dig a little into the scalp. Must be imbued with [Divination](#divination-arcwit) or [Telepathy](#telepathy-arcwit) magic. | 60 | `1 / QoD` | 3 |
| **Mourning Nail**         | 1    | 3               | A blackened iron nail intended to be driven into a corpse or its coffin. Once done so, the deceased's spirit cannot be summoned, recalled or compelled to return to the living world. Ghosts that have already manifested are banished. | Gravestone; Iron nail; [Soul-Binding](#soul-binding-arctough) magic. | 18 | `3 / QoD` |  |
| **Peeping Mirror**        | 1    | 1               | Once a day, allows querying for a single person or object, which it then shows, no matter where they are. However, only its target is clearly visible, and everything in the peripheral blurred and foggy. | Looking-Glass; Phasite; Maroonite; A mirror-surface | 60 | `1 / QoD` |  |
| **Portable Cloud**        | 1    | 1               | When released from its container, the portable cloud can either form a temporary solid surface, in a `3` Field cube, for `3` Rounds, or form a dense fog in a `10` Field cube. All Tests requiring vision from within or through the fog suffer `+1` Ob. | Crushed [Aeronite](#magic-crystals); An airtight container | 20 | `3 / QoD` |  |
| **Saint's War Horn**      | 1    | 1               | When blown into, its deep, sonorous voice bolsters the hearts and minds of the wielder and their allies, while demoralizing their foes. If [Momentum](./strive-core.md#momentum) is negative, upon use, increases Momentum by `+30`. If used while Momentum is in the positive, its tone changes into an agonizing screech, that reduces Momentum by `-30`. After that, its voice turns mute, for `3` days. Can only be used during Combat. | Resonite; Migranite; Imbued with [Telepathy](#telepathy-arcwit) magic. | 30 | `1 / QoD` | 3 |
| **Screaming Wax**         | 1    | 3               | A special sealing wax that, when its seal is broken, changes colour permanently and emits a sharp whistle, for a minute. It cannot be restored to its original state by melting or reshaping it. It does not prevent someone from breaking the seal. | Whistlite; Beeswax; Red pigment; [Artificing](#artificing-arcwit). | 12 | `4 / QoD` |  |
| **Scribe's Cheat**        | 1    | 3               | A small inkwell containing ink that magically copies any piece of writing, or symbol, from a surface below the one it is applied to. For basic use, lay a sheet of paper onto a page of a book, spill the ink over the sheet of paper, and the ink will form into an exact copy of the writing found on the book's page beneath the sheet of paper. | Lumenite; Resonite; any ink; [Artificing](#artificing-arcwit) magic. | 12 | `4 / QoD` |  |
| **Unmasking Mirror**      | 1    | 1               | A polished silver mirror that shows the true appearance of anything reflected in it, ignoring magical visual disguises and illusions. It does not undo actual physical transformations. | Looking-Glass; Silver mirror plate; [Illusion](#illusion-arcawar) and [Divination](#divination-arcwit) magic. | 30 | `2 / QoD` |  |
| **Voidstone's Affection** | 1    | 1               | Carved from Voidstone and imbued with illusion magic, this mask causes anyone who looks into its eyes to feel a strong affection toward the wearer. This effect lasts `4` QoDs, after which the victim returns to their senses - often with anger and disappointment in their heart. The wearer must, upon placing the mask on their face, succeed a Self-Control Test at Ob `3`, or else becomes *insane* for `1` QoD. This may range from extreme paranoia to misplacing all their belongings, running around naked, to bouts of inane ramblings or to bursts of misguided creativity. | Voidstone (up to the GM); Migranite; Serenite; Imbued with [Telepathy](#telepathy-arcwit) magic. | 30 | `1 / QoD` |  |
| **Whistling Jar**         | 1    | 1               | When blown into, the otherworldly whistle from this odd-shaped bone-made jar can summon ghosts from nearby corpses, who may be less than thrilled about their return to the plane of the living. | Gravestone; Resonite; [Soul-Binding](#soul-binding-arctough) magic. | 30 | `1 / QoD` |  |

### Magic Crystals
These are the system-defined magic Crystals. The list is non-exhaustive and you are encouraged to come up with your own additions!

| Rarity     | Name                     | Description                                                                       | Charges | Socket Effect(s)   | Socket Penaltie(s) | Spell(s)           |
| ---------- | ------------------------ | --------------------------------------------------------------------------------- | ------- | ------------------ | ------------------ | ------------------ |
| Common     | **Aeronite**             | A light-blue crystal with a foggy inside.                                         | 5       | Armor/Shield: Extend the time you can hold your breath by `3` Rounds. <br>Weapon: Briefly draw the air from the target's lungs. If they are holding their breath, the time is reduced by `2` Turns. Attacks that threaten the target's Concentration cause them `+1` Ob for their Test to maintain it. | Airborne toxins always find a way into your lungs. If you are in the AoE of a toxin, always suffer `2` Poison Damage every Tick. | Create a bubble of purified, breathable air around you, in a `2` Fields AoE radius, that lasts `3` Rounds. |
| Common     | **Anchorite**            | A dense, dark-blue crystal that feels unnaturally heavy.                          | 5       | Armor/Shield: Increase your Stability by `2`. <br>Weapon: Increase a Forced-Movement effect by `2` Fields. | Upon activation, also reduce your movement speed by `1` Field per AP spent, for one Round. |  |
| Common     | **Cryonite**             | A dull, white-blue crystal that is very cold to the touch.                        | 5       | Armor/Shield: Reduce suffered Burning Damage by `2` points. <br>Weapon: Cause an additional `2` points of Freezing Damage on an Attack. | Always increase suffered Freezing Damage by `2` points. | Cause `1` [Frostbitten](./strive-core.md#frostbitten) to a creature in hand's reach. |
| Common     | **Emberite**             | A warm, orange-red crystal that never quite cools down.                           | 5       | Armor/Shield: Reduce suffered Freezing Damage by `2` points. <br>Weapon: Cause an additional `2` points of Burning Damage on an Attack. | Always increase suffered Burning Damage by `2` points. | Cause `1` [Immolated](./strive-core.md#immolated) to a creature in hand's reach. |
| Common     | **Gripstone**            | A slightly rough crystal that seems to cling to everything it touches.            | 5       | Armor/Clothing: `+1` Edge on a Test to maintain your grip or resist being disarmed. | Always suffer `-1D` on any Test requiring delicate manipulation. |  |
| Common     | **Lumenite**             | A star-shaped crystal, glowing in a warm yellow.                                  | 5       | Emit a bright light in a `5` Field AoE radius. | Always suffer `-1` to Stealth. | Focus the light into a bright beam, in a `20` Field AoE line, that lasts `3` Rounds. |
| Common     | **Maroonite**            | A tear-drop shaped, maroon-red crystal that feels warm to the touch.              | 1       | Armor/Shield: When suffering Bleeding, reduce it by `2` points. <br>Weapon: When causing Bleeding, increase it by `1` point. | Upon activation, everyone else, in a `10` Field radius around, always intuitively knows the crystal's location, for `3` Rounds. | Hold the crystal to a sample of blood. For a short moment, you are now intuitively aware of the direction in which to find the creature that it belongs to. |
| Common     | **Resonite**             | An obsidian crystal that hums deafeningly when struck.                            | 5       | Weapon: Cause an additional `2` points of Bludgeoning Damage on an Attack against an opponent wearing armor. | Always, when suffering Damage while wearing armor, suffer an additional `2` of Bludgeoning Damage. | Strike the Crystal and cause it to hum deafeningly, making all hearing impossible in a `5` Field AoE radius, for `1` Round. |
| Common     | **Rubite**               | A deep-red crystal that makes you feel alive.                                     | 3       | When causing Damage, leech `4` HP from the target. | Upon activation, also transfer `1` point of Bleeding from the target to yourself, if it has any. | Fill yourself with rage, granting you `+1` Grit Point, but also causing yourself `2` points of [Berserk](./strive-core.md#berserk). |
| Common     | **Serenite**             | A clear crystal with a nebulous inside that changes color with your thoughts.     | 3       | Armor/Shield: When suffering [Berserk](./strive-core.md#berserk), [Jealous](./strive-core.md#jealous) or [Terrified](./strive-core.md#terrified), reduce its severity by `2` points. | Always suffer `+1` Ob on Tests to shrug off [Pacified](./strive-core.md#pacified). | Inflict `2` points of [Pacified](./strive-core.md#pacified) on a creature in hand's reach. |
| Rare       | **Echoite**              | A smoky grey crystal with concentric rings that vibrate faintly when exposed to sound. | 4       |  |  | Record up to one minute of sound. The recording can subsequently be played back at its original volume. Only one recording can be stored at a time. |
| Rare       | **Faultstone**           | An ochre-coloured crystal with dark, branching lines running through its interior. | 4       |  |  | When touching an inanimate object, reveal its weakest structural point, hidden mechanical vulnerabilities or poorly secured components. This does not reveal unrelated hidden contents. When touching a creature, reveal one of its weaknesses or strengths. |
| Rare       | **Gravestone**           | A jagged, stone-grey crystal with streaks of ghostly green.                       | 3       | Armor/Shield: Compel an undead creature, up to `3` Fields away, to ignore you, for `1` Round. <br>Weapon: When causing Damage to an undead creature, cause it to become Terrified of you, for `1` Round. | Always suffer an additional `1` point of Psychic Damage when an undead creature successfully Attacks you. | Temporarily capture a wandering ghost or recall the ghost of a creature that died no more than one QoD ago, and trap them inside an Asset of your choice, for `5` Rounds. With a successful Persuasion Test at Ob `2`, you may interrogate the ghost: <br>`≤ 1`: you may ask two questions, of which the ghost must answer one fully and truthfully. <br>`= 2`: you may ask three questions, of which the ghost must answer two fully and truthfully. <br>`≥ 3`: you may ask five questions, of which the ghost must answer four fully and truthfully.<br>Once the ghost is free of the Crystal's magic, it may become angry at what you've done. |
| Rare       | **Migranite**            | A jagged, muddy-red crystal.                                                      | 3       | Weapon: Cause a creature you Damage to suffer `their Wit * 2` Psychic Damage. | When suffering Damage yourself, you always suffer an additional `your Wit` Psychic Damage. | Cause a creature in hand's reach to suffer `their Wit` Psychic Damage and to drop all their current Concentration effects. |
| Rare       | **Whistlite**            | A clear crystal with a silver streak across it.                                   | 2       | Door/Wall: Designates a `3` Field AoE line facing away from it. Whenever anything at least fist-sized passes this threshold, it emits a sharp whistling noise. <br>Armor/Shield/Clothing: When squeezed, emits a loud shriek that draws the attention of all hostile creatures, in a `10` Field AoE radius, taunting them into focusing on you. | The Crystal always emits a quiet, low hum while installed in a Socket. | When pressed strongly against a surface, the Crystal partly fuses with it. This designates a `5` Field AoE line facing away from it. Whenever anything at least fist-sized passes this threshold, it emits a sharp whistling noise. This consumes the Crystal and it ceases functioning after `3` days. |
| Legendary  | **Foldglass**            | An unusually thin, transparent crystal with an interior that appears much deeper than its physical dimensions. | 1       | Clothing: One Bulk `≤ 1` Asset can be hidden within the Crystal, which cannot be detected through ordinary searches. Retrieving the Asset from the Crystal costs only `1` AP, causes no Arcane Slag and doesn't require a Test. But it does still consume a Charge. | | Open a tear into a temporary pocket dimension, a mere `20` Fields AoE cube in size. You can close the tear once the crystal is inside the pocket dimension, but until then, anyone or anything can enter it freely. From within the pocket dimension, you can open the tear again, which then begins pulling everything inside your pocket dimension towards it, with ever increasing force, until eventually forcefully evicting all things inside the pocket dimension and puffing out in a shower of sparks. There is no limit on how long the pocket dimension can exist, until you open the tear again. |
| Legendary  | **Looking-Glass**        | A fist-sized, oval, muddy obsidian crystal that clears up when held to a surface. | 3       |  |  | When held onto a thin surface, like a wall or door, it becomes clear, and shows a picture of the other side of the obstacle, as if it weren't there. However, light does not travel through the Looking-Glass. If the other side is dark, then you will see nothing but blackness. |
| Legendary  | **Memorite**             | A vaguely key-shaped, golden crystal.                                             | 1       |  |  | When held against a creature's head, and turned clockwise, it makes the creature forget everything it witnessed in the last `6` hours (= QoD). But when turned counter-clockwise, the creature becomes receptive to a new memory, that you may now implant and which the creature will accept as if it had always been there. If the crystal is used again, or destroyed, then the memory of the last creature it affected is restored to its proper state. |
| Legendary  | **Phasite**              | A barely visible, highly translucent crystal that seems to shift constantly.      | 1       | Armor/Shield: When being Attacked, the Attack phases through you, causing no harm. <br>Weapon: When Attacking with a weapon, let it phase through your opponent's Defense, giving them no chance to Defend themself. You may immediately resolve the Damage and other effects of your Attack. | Always cause an ally targeting you with an ability `+1` Ob. | When pressed onto a thin obstacle, like a wall or door, it begins to phase through, capable of pulling its holder with it, letting them pass through the obstacle as if it weren't there. |
| Legendary  | **Solite**               | A smooth, perfectly spherical gem that emits a piercing, warm light, like a small sun, which penetrates any obstacle as if it weren't there, in a `10` Field AoE radius. The Crystal's light dims when uncharged. | 2       | Armor: When suffering an Injury, instantly set it to Treated. <br>Weapon: Deal an additional `10` Pure Damage to corrupted, demon, undead and voidling creatures. | `+1` Ob to Stealth while the Crystal is Charged. | Grant `+10` Temporary HP to all creatures in a `10` Field AoE radius. |
| Legendary  | **Warpite**              | Light bends around this crystal, making it impossible to actually see.            | 1       | Armor/Shield: `+3D` and `+1` Edge on a Stealth Test. | While the crystal isn't charged, suffer `+1` Ob to all Stealth Tests. | Teleport to a spot you can see, up to `10` Fields away. |
| Legendary  | **Whisperite**           | A pearlescent crystal with a faint silver filament running through its entire length. These Crystals always occur in linked pairs. | 2       |  |  | Transmit a short spoken message to another linked Whisperite over a long distance. |

#### Magic Crystal Synergies
These are the system-defined magic [Crystal Synergies](#synergies). The list is non-exhaustive and you are encouraged to come up with your own additions!

| Crystal A         | Crystal B         | Socket Synergy  | Spell Synergy   |
| ----------------- | ----------------- | --------------- | --------------- |
| **Aeronite**      | **Lumenite**      |  | The breathable bubble created by the Aeronite increases to a `3` Field AoE radius and is also illuminated by the Lumenite. The light is contained entirely within the bubble and cannot be seen from the outside. |
| **Aeronite**      | **Resonite**      |  | The breathable bubble created by the Aeronite increases to a `3` Field AoE radius and creates a sound barrier. Creatures inside cannot hear anything from outside, nor can creatures outside hear anything originating inside. |
| **Anchorite**     | **Gripstone**     | When you are grappling a creature, prevent them from breaking free, bypassing any Test. | |
| **Cryonite**      | **Emberite**      | Produce an instantaneous cloud of dense steam in a `3` Field AoE radius, which obscures visibility for `1` Round, causing `+1` Ob to all Tests requiring vision within or through the cloud. | |
| **Echoite**       | **Resonite**      |  | An Echoite's stored recording can be amplified and played back at much higher volume. |
| **Echoite**       | **Whisperite**    |  | An Echoite's stored recording can be transmitted through a linked Whisperite and played back remotely. |
| **Faultstone**    | **Resonite**      | Weapon: Attacks against an opponent wearing armor always count as `+1` degree of [Flanking](./strive-core.md#flanking). | When both Crystals are pressed together and against a surface, a deafening hum is emitted from the Resonite, which then sinks into the structure of the surface, becoming quieter and causing the entire structure to hum ominously, causing the weakest structural point to fail or at least weaken to the point it could be undone manually. |
| **Gravestone**    | **Memorite**      | | When successfully interrogating a ghost imprisoned by Gravestone, preserve one of the ghost's answers as a living memory. Anyone touching the Memorite to their forehead can experience that memory from the ghost's perspective. The memory is subjective and may be incomplete or mistaken. |
| **Gravestone**    | **Whistlite**     | The Whistlite only triggers when an undead creature or ghost crosses its designated threshold. | The Whistlite only triggers when an undead creature or ghost crosses its designated threshold. |
| **Looking-Glass** | **Foldglass**     |  | While inside Foldglass's pocket dimension, hold Looking-Glass against its boundary. It shows the corresponding view of the outside world, as though the boundary weren't there. However, light does not pass through the Looking-Glass. If the other side is dark, you will see nothing but blackness. It is **not** possible to also combine this with a Lumenite. |
| **Looking-Glass** | **Warpite**       |  | When both Crystals are held against a surface, you can teleport to a spot you can see, through the obstacle, up to `10` Fields away, provided that the obstacle is no thicker than this. |
| **Lumenite**      | **Cryonite**      | Armor/Shield: Reduce suffered Burning Damage for you and all other creatures, in a `3` Field AoE radius, by `2` points. But also always increase all suffered Freezing Damage by `4` points. | When activated, cast a brief, crystalline-blue beam, in a `10` Field AoE line that causes `1` point of [Frostbitten](./strive-core.md#frostbitten) on everything it hits. |
| **Lumenite**      | **Emberite**      | Armor/Shield: Reduce suffered Freezing Damage for you and all other creatures, in a `3` Field AoE radius, by `2` points. But also always increase all suffered Burning Damage by `4` points. | When activated, cast a brief, burning-orange beam, in a `10` Field AoE line that causes `1` point of [Immolated](./strive-core.md#immolated) on everything it hits. |
| **Lumenite**      | **Looking-Glass** |  | When both Crystals are held onto a thin surface, like a wall or door, the Looking-Glass becomes clear, and shows a picture of the other side of the obstacle, as if it weren't there. The light from the Lumenite travels through the Looking-Glass into the other side of the obstacle, illuminating it brightly. However, any creature on the other side may be surprised by their environment suddenly lighting up. |
| **Lumenite**      | **Solite**        | Armor/Shield/Clothing: Dim the light radius to a `3` Field AoE radius. When any creature within this radius suffers an Injury, instantly set it to Treated. | When activated, cast a bright beam, in a `10` Field AoE line, that lasts `3` Rounds and grants `4` Temporary HP every Tick. |
| **Maroonite**     | **Rubite**        | When causing Damage to another creature, choose: cause `2` points of Bleeding, OR leech `8` HP from the target. | Fill yourself with rage, granting you `+2` Grit Points and instantly become aware of the weakest or most injured creature in a `10` Field AoE radius around you, and suffer `+2` points of Berserk, directed at that creature. |
| **Memorite**      | **Solite**        | | Project a living creature's memories of the last `6` hours (= QoD) into a holographic image. The projection reproduces what the creature actually witnessed, from its own perspective. It cannot reveal anything the creature did not perceive, nor does it provide interpretations or conclusions. |
| **Migranite**     | **Whistlite**     | Weapon: Cause all creatures (including your allies) in a `5` Field AoE radius to suffer `their Wit` as Psychic Damage and to drop all their current Concentration effects. | When both Crystals are pressed strongly against a surface, they both fuse together and onto the surface. This designates a `5` Field AoE line facing away from it. Whenever a creature passes this threshold, the Crystals emit a sharp whistling noise and the creature is [Stunned](./strive-core.md#stunned) for `1` Round. This consumes the Crystals and they cease functioning after `1` day. |
| **Phasite**       | **Looking-Glass** |  | While Looking-Glass is held against a thin obstacle, Phasite allows the user to extend one hand and any held tool through it. The user can manipulate objects on the other side, provided they are within arm's reach. This does not allow pulling things from the other side back through the obstacle. |
| **Rubite**        | **Serenite**      |  | When Rubite's Spell causes Berserk, Serenite may immediately consume a Charge to reduce the resulting Berserk by `2` points. |
| **Solite**        | **Warpite**       | Both Crystals' Stealth Penalty is always negated. | Grant `+10` Temporary HP to all creatures in a `5` Field AoE radius, at a spot of your choosing, up to `10` Fields away. |

## Lists of Skills
The following list does not and cannot aim to be a complete listing of all possible Skills in game. Adding new Skills as necessary will have to be done by the GM. 

### Physical Skills
These Skills have a dominant physical aspect and are directly tied to a Character's *physical Attributes*. 

#### Rune-Using (Agi/Wit)
Skill at using [Magic Runes](#runes). 

| Level | Name                 | AP | Ob     | Descripti          |
| ----- | -------------------- | -- | ------ | ------------------ |
| 4     | Hot Potato           | 1  | 3      | If using a Rune would fail and result in a [Spell-Backfire](#spell-backfire), drop the Rune, causing it to fire at...<br> `≤ 1`: `-1` SI. <br> `= 2`: `-2` SI. <br> `≥ 3`: `-3` SI. |

#### Sailing (Awar/Wit)
Steering and maintaining a naval vessel. 

#### Weapon \<Axe\> (Str/Str)
Skill for [Axe](#axe) type weapons, both one and two-handed. A straight-forward solution to your problems, that combines cutting and impact force and can viciously bleed your enemies. 

Traits: [Melee](./strive-core.md#foundational-weapon-traits)

| Level | Name                 | AP | Ob          | Description <br> Damage                   |
| ----- | -------------------- | -- | ----------- | ----------------------------------------- |
| 0     | Basic Attack         | 2  | Opposed     | Strike a ST. <br> `≤ 1`: `5` Slashing OR `5` Bludgeoning <br> `= 2`: `7` Slashing OR `6` Bludgeoning <br> `≥ 3`: `10` Slashing OR `8` Bludgeoning |
| 0     | Savage Slash         | 2  | Opposed + 1 | Strike a ST, focusing on a precise cut. <br> `≤ 1`: `5` Slashing; `+1` [Bleeding](./strive-core.md#bleeding) <br> `= 2`: `6` Slashing; `+2` [Bleeding](./strive-core.md#bleeding) <br> `≥ 3`:  `7` Slashing; `+3` [Bleeding](./strive-core.md#bleeding) |
| 2     | Cleave               | 3  | 2           | Attack up to `2` targets at once, in a `2` Field AoE cone in front of you. <br> `≤ 1`: `5` Slashing <br> `= 2`: `5` Slashing; `+1` [Bleeding](./strive-core.md#bleeding) <br> `≥ 3`: `7` Slashing; `+1` [Bleeding](./strive-core.md#bleeding) |

#### Weapon \<Light Blade\> (Agi/Str)
Skill for any [Light Blade](#light-blade) type weapons, such as daggers and one-handed swords. Versatile, but best used against inconvenienced foes, with an emphasis on Piercing Damage. 

Traits: [Melee](./strive-core.md#foundational-weapon-traits)

| Level | Name                 | AP | Ob          | Description <br> Damage                   |
| ----- | -------------------- | -- | ----------- | ----------------------------------------- |
| 0     | Basic Attack         | 2  | Opposed     | Strike a ST. <br> `≤ 1`: `6` Piercing OR `3` Slashing <br> `= 2`: `7` Piercing OR `4` Slashing <br> `≥ 3`: `9` Piercing OR `6` Slashing |
| 1     | Artery Cut           | 2  | Opposed + 1 | Target a ST's arteries. `-1 Ob` against [Proned](./strive-core.md#prone) or [Grappled](./strive-core.md#grappled) targets. <br> `≤ 1`: `1` Pure; `+1` [Bleeding](./strive-core.md#bleeding) <br> `= 2`: `2` Pure; `+2` [Bleeding](./strive-core.md#bleeding) <br> `≥ 3`: `3` Pure; `+3` [Bleeding](./strive-core.md#bleeding) |
| 1     | Grappling Feint      | 2  | Opposed - 1 | Attack a ST with a feint, immediately close the distance and [Grapple](./strive-core.md#grappled) them. |
| 2     | Target Weak-Spot     | 2  | Opposed + 2 | Strike a ST. `-2 Ob` against [Proned](./strive-core.md#prone) or [Grappled](./strive-core.md#grappled) targets. <br> `≤ 1`: `5` Pure <br> `= 2`: `6` Pure <br> `≥ 3`: `8` Pure |

#### Weapon \<Long Blade\> (Agi/Str)
Skill for any [Long Blade](#long-blade) type weapons, such as longswords and great-swords. Versatile and powerful, with an emphasis on Slashing Damage. 

Traits: [Melee](./strive-core.md#foundational-weapon-traits), [Long Reach](./strive-core.md#general-weapon-traits)

| Level | Name                 | AP | Ob          | Description <br> Damage                   |
| ----- | -------------------- | -- | ----------- | ----------------------------------------- |
| 0     | Basic Attack         | 2  | Opposed     | Strike or stab a ST. <br> `≤ 1`: `7` Slashing OR `4` Piercing OR `3` Bludgeoning <br> `= 2`: `9` Slashing OR `6` Piercing OR `4` Bludgeoning <br> `≥ 3`: `12` Slashing OR `9` Piercing OR `6` Bludgeoning |
| 1     | Helping Blade        | 1  |             | **Reaction**: When an adjacent ally Attacks a foe, grant them `+1D` for their Attack, as you attempt to bind the enemy's weapon with your own, granting your ally a brief opening. |
| 2     | Half-Sword           | 2  | Opposed + 1 | **Reaction**: When being Attacked, parry the Attack in the half-sword grip and attempt to apply it as a lever on your foe. `-2` Ob if you are wearing medium or heavy armor. Throw your enemy to the ground, rendering them [Prone](./strive-core.md#prone) OR disarm them OR attack a weak spot and deal `5` Pure Damage. |
| 3     | Whirlwind            | 3  | 2           | With energetic swings of your weapon, let yourself be turned around by the flying blade, spinning like a carroussel and moving in a direction of your choosing, up to `3` Fields far. All other creatures, including allies, immediately adjacent to you, are forced back by your onslaught. This counts as an AoE `1` radius Attack. This does not provoke Opportunity Attacks against you but may provoke them for everyone you force back. <br> `≤ 1`: `4` Slashing; Knock-Back `1` Field <br> `= 2`: `5` Slashing; Knock-Back `2` Fields <br> `≥ 3`: `6` Slashing; Knock-Back `3` Fields |

#### Weapon \<Chained Blade\> (Agi/Agi)
Skill for [Chained Blade](#chained-blade) type weapons, an exotic and fantastical weapon type that uses an angled blade at the end of a light chain. A very versatile support weapon that rewards a high degree of mastery. 

Traits: [Melee](./strive-core.md#foundational-weapon-traits), [Ranged (max. `6`)](./strive-core.md#foundational-weapon-traits), [Prefer Range](./strive-core.md#general-weapon-traits)

| Level | Name                 | AP | Ob          | Description <br> Damage                   |
| ----- | -------------------- | -- | ----------- | ----------------------------------------- |
| 0     | Basic Attack         | 2  | Opposed     | Throw the weapon just past a ST and then with a flick, make it jump at their back. <br> `≤ 1`: `4` Slashing <br> `= 2`: `7` Slashing <br> `≥ 3`: `10` Slashing |
| 0     | Come Closer          | 2  | Opposed     | Throw the weapon just past a ST and then yank it back, catching them with it and pulling them closer to you. If the target is much larger and/or heavier than you, then you may pull *yourself* closer to them, for the same distance. <br> `≤ 1`: `2` Fields; `2` Slashing <br> `= 2`: `3` Fields; `3` Slashing <br> `≥ 3`: `4` Fields; `4` Slashing |
| 2     | Leg Sweep            | 2  | Opposed - 1 | Swing the weapon at length and low, to sweep for an opponent's legs. Upon impact, yank the chain to sweep them off their feet, rendering them [Prone](./strive-core.md#prone). |
| 4     | Think Twice          | 1  |             | **Reaction**: Once per Round, when an ally Attacks a foe, and the foe is in your weapon's reach, grant your ally `+1` [Edge](./strive-core.md#edge) for their Attack, as you throw your weapon in a feint at the same enemy, to confuse and distract them! |

#### Weapon \<Crusher\> (Str/Tough)
Skill for [Crusher](#crusher) type weapons, with a dedicated *impact zone*, such as clubs and maces. Benefits from your Strength and is good for tiring out foes. 

Traits: [Melee](./strive-core.md#foundational-weapon-traits)

| Level | Name                 | AP | Ob          | Description <br> Damage                   |
| ----- | -------------------- | -- | ----------- | ----------------------------------------- |
| 0     | Basic Attack         | 2  | Opposed     | Strike a ST. <br> `≤ 1`: `4` Bludgeoning <br> `= 2`: `5` Bludgeoning <br> `≥ 3`: `5 + Str` Bludgeoning |
| 0     | Knockout Blow        | 2  | Opposed     | Strike a ST. <br> `≤ 1`: `3` Bludgeoning; `-2` [Stamina](./strive-core.md#stamina--strain) to the target. <br> `= 2`: `4` Bludgeoning; `-2` [Stamina](./strive-core.md#stamina--strain) to the target. <br> `≥ 3`: `5` Bludgeoning; `-3` [Stamina](./strive-core.md#stamina--strain) to the target. |
| 1     | Mighty Smash         | 3  | Opposed + 1 | Strike a ST. Costs `2` AP/Guarded to Defend against! <br> `≤ 1`: `2 + Str` Bludgeoning; Knock-Back `1` Field <br> `= 2`: `3 + Str` Bludgeoning; Knock-Back `2` Fields <br> `≥ 3`: `5 + Str` Bludgeoning; Knock-Back `3` Fields |

#### Weapon \<Polearm\> (Str/Tough)
Skill for [Polearm](#polearm) type weapons, like halberds, voulges, bardiches and pollaxes. An ideal support weapon, that can be used from the back-row. 

Traits: [Melee](./strive-core.md#foundational-weapon-traits), [Long Reach](./strive-core.md#general-weapon-traits), [Prefer Range](./strive-core.md#general-weapon-traits)

| Level | Name                 | AP | Ob          | Description <br> Damage                   |
| ----- | -------------------- | -- | ----------- | ----------------------------------------- |
| 0     | Basic Attack         | 2  | Opposed     | Strike or stab a ST. <br> `≤ 1`: `5` Slashing OR `6` Piercing <br> `= 2`: `7` Slashing OR `7` Piercing <br> `≥ 3`: `10` Slashing OR `8` Piercing |
| 1     | Blade Barrier        | 1  |             | **Concentration (2)**: Until the start of your next Turn, you can freely Attack, with a Basic Attack, any creature that moves into a spot within reach at Ob `+1` and if successful, force them back `1` Field. However, you can do so only once per creature, per Round. |
| 2     | Snatch               | 3  | 2           | Attack up to `2` targets at once, in a `3` Field AoE line in front of you and drive them back, or pull them closer. <br> `≤ 1`: `4` Piercing; Pull `1` OR Knock-Back `1` <br> `= 2`: `5` Piercing; Pull `2` OR Knock-Back `2` <br> `≥ 3`: `7` Piercing; Pull `3` OR Knock-Back `3` |

#### Weapon \<Short-Bow\> (Agi/Awar)
Skill for [Short-Bow](#short-bow) type weapons. Versatile, but light on Damage and short-ranged. 

Traits: [Ranged (10 DI)](./strive-core.md#foundational-weapon-traits), [Range Only](./strive-core.md#general-weapon-traits)

| Level | Name                 | AP | Ob          | Description <br> Damage                   |
| ----- | -------------------- | -- | ----------- | ----------------------------------------- |
| 0     | Loose                | 2  | Opposed     | Shoot a ST. <br> `≤ 1`: `4` Piercing <br> `= 2`: `5` Piercing <br> `≥ 3`: `6 + Awar` Piercing  |
| 1     | Double Pin           | 2  | Opposed     | Shoot `2` MST in their foot, [Rooting](./strive-core.md#rooted) them in-place until the end of their next Turn. <br> `≤ 1`: `2` Piercing <br> `= 2`: `3` Piercing <br> `≥ 3`: `4` Piercing |
| 2     | Double Shot          | 2  | Opposed + 1 | Shoot up to `2` MST at once. <br> `≤ 1`: `3` Piercing <br> `= 2`: `4` Piercing <br> `≥ 3`: `5 + Awar` Piercing |

#### Weapon \<Longbow\> (Awar/Str)
Skill for [Longbow](#longbow) type weapons. Great Damage and range, but no utility. 

Traits: [Ranged (15 DI)](./strive-core.md#foundational-weapon-traits), [Range Only](./strive-core.md#general-weapon-traits)

| Level | Name                 | AP | Ob          | Description <br> Damage                   |
| ----- | -------------------- | -- | ----------- | ----------------------------------------- |
| 0     | Loose                | 2  | Opposed     | Shoot a ST. <br> `≤ 1`: `5` Piercing <br> `= 2`: `6` Piercing <br> `≥ 3`: `8` Piercing |
| 2     | Heavy Shot           | 2  | Opposed + 1 | Shoot a ST. `+1` [Strain](./strive-core.md#strain) to self. <br> `≤ 1`: `5 + Str` Piercing <br> `= 2`: `6 + Str` Piercing <br> `≥ 3`: `8 + Str` Piercing   |

#### Weapon \<Crossbow\> (Awar/Awar)
Skill for [Crossbow](#crossbow) type weapons. Deadly, with good range, but slow to reload and offering only little utility. 

Traits: [Ranged (15 DI)](./strive-core.md#foundational-weapon-traits), [Prefer Range](./strive-core.md#general-weapon-traits), [Slow Reload](./strive-core.md#general-weapon-traits)

| Level | Name                 | AP | Ob          | Description <br> Damage                   |
| ----- | -------------------- | -- | ----------- | ----------------------------------------- |
| 0     | Loose                | 2  | Opposed     | Shoot a ST. <br> `≤ 1`: `6` Piercing <br> `= 2`: `8` Piercing <br> `≥ 3`: `10` Piercing |
| 1     | Pin                  | 2  | Opposed     | Shoot a ST in their foot, [Rooting](./strive-core.md#rooted) them in-place until the end of their next Turn. <br> `≤ 1`: `4` Piercing <br> `= 2`: `5` Piercing <br> `≥ 3`: `6` Piercing |

#### Weapon \<Firearm\> (Awar/Tough)
Skill for [Firearm](#firearm) type weapons. It takes great discipline to not flinch at the sparks and smoke upon ignition. Very deadly, but also very slow to reload and without any utility. 

Traits: [Ranged (10 DI)](./strive-core.md#foundational-weapon-traits), [Prefer Range](./strive-core.md#general-weapon-traits), [Very Slow Reload](./strive-core.md#general-weapon-traits)

| Level | Name                 | AP | Ob          | Description <br> Damage                   |
| ----- | -------------------- | -- | ----------- | ----------------------------------------- |
| 0     | Fire                 | 2  | Opposed + 1 | Shoot a ST. <br> `≤ 1`: `8` Piercing + `2` Pure <br> `= 2`: `10` Piercing + `3` Pure <br> `≥ 3`: `12` Piercing + `4` Pure |

### Knowledge Skills
These Skills have a dominant mental aspect and are strongly related to a Character's *mental Attributes*. 

#### Heraldry (Awar/Wit)
The ability to tell noble houses apart and to know their heraldry. 

#### Magic School < School > (< Attribute >)
Knowledge and experience in a specific [Magic School](#list-of-magic-schools). 

See also [Testing Magic](#testing-magic). 

### Artisan Skills
All artisan Skills require a mix of physical and mental Attributes, for the purpose of creating a wide variety of things. Mechanically speaking, these are [Crafting](#crafting--research-projects) Skills.

#### Armor Smithing (Str/Wit)
The ability to make armor from conventional materials, such as metal and leather. 

[Crafting](./strive-core.md#projects):
* [Light Armor](#light-armor) (1x)
* [Medium Armor](#medium-armor) (1x)
* [Heavy Armor](#heavy-armor) (1x)
* [Asset Socket](#sockets-in-assets) (but only for armor)

#### Ambersmithing (Str/Wit)
The ability to make things from [Amberite](#amberite) and [Ambersteel](#ambersteel). 

[Crafting](./strive-core.md#projects):
* Adding [Ambersteel](#ambersteel) to [Armor](#armor-traits) and [Weapons](#weapon-traits).

#### Alchemy (Arc/Wit)
The ability to brew alchemical potions, create powders, mixtures and other substances, as well as the ability to tell these things apart. 

[Crafting](./strive-core.md#projects):
* For every `Q` past `2`, choose one of the following:
  * Gain `+1` amount of your product. 
  * Gain a secondary product whose Quality is `1` Level lower. 
* [Acid Bomb](#general-assets) (3x)
* [Calming Tea](#general-assets) (3x)
* [Dragon's Breath Potion](#general-assets) (2x)
* [Fire Pot](#general-assets) (2x)
* [Invigorating Potion](#general-assets) (2x)
* [Laudanum Potion](#general-assets) (3x)
* [Night-Eye Potion](#general-assets) (2x)
* [Poison Resistance Potion](#general-assets) (2x)
* [Smoke Bomb](#general-assets) (3x)

At Level `4+`, you may also craft the following:
* [Blackpowder Bomb](#general-assets) (2x)
* [Illusionist's Powder](#general-assets) (2x)
* [Love Potion](#general-assets) (1x)

At Level `5+`, you may also craft the following:
* [Sleeping Poison](#general-assets) (1x)

At Level `6+`, you may also craft the following:
* [Death Fog](#general-assets) (1x)
* [Paralyzing Poison](#general-assets) (1x)

#### Brewing (Wit/Wit)
The brewing of alcoholic beverages. 

[Crafting](./strive-core.md#projects):
* [Keg Of Alcohol](#general-assets) (1x)

#### Blacksmithing (Agi/Str)
The ability to create every-day Assets and tools from metal. 

[Crafting](./strive-core.md#projects):
* [Tools](#general-assets) (2x)
* [Trap: Bear](#general-assets) (1x)
* [Asset Socket](#sockets-in-assets) (but only for non-armor and non-weapons)

#### Bow-Making (Agi/Awar)
The ability to craft bows and crossbows. 

[Crafting](./strive-core.md#projects):
* [Short-Bow](#short-bow) (1x)
* [Longbow](#longbow) (1x)
* [Crossbow](#crossbow) (1x)

#### Carpentry (Agi/Str)
The ability to shape wood to craft predominantly wooden things. 

[Crafting](./strive-core.md#projects):
* Furniture (1x)

#### Clothesmaking (Agi/Wit)
The ability to make comfortable, well-fitting and decorated clothes. 

[Crafting](./strive-core.md#projects):
* [Clothing](#general-assets) (1x)

#### Engineering (Agi/Wit)
The ability to plan and construct complex mechanisms and devices. 

[Crafting](./strive-core.md#projects):
* [Trap: Acid](#general-assets) (1x)
* [Trap: Bear](#general-assets) (1x)
* [Trap: Cage/Net](#general-assets) (1x)
* [Trap: Powder](#general-assets) (1x)
* [Trap: Rune/Scroll](#general-assets) (1x)
* [Trap: Shooter](#general-assets) (1x)
* [Trap: Windfist](#general-assets) (1x)
* [Magic Recorder](#general-assets) (1x)

#### Fletching (Agi/Awar)
The ability to efficiently craft arrows, bolts and javelins. 

[Crafting](./strive-core.md#projects):
* [Arrows](#general-assets) (20x)
* [Bolts](#general-assets) (20x)

At Level `4+`, you may also craft the following:
* [Acid Arrows](#general-assets) (10x)
* [Explosive Arrows](#general-assets) (5x)
* [Poison Arrows](#general-assets) (10x)

#### Glass-Blowing (Agi/Agi)
The ability to make objects from glass. 

[Crafting](./strive-core.md#projects)

#### Goldsmithing (Agi/Agi)
The ability to make jewelry from precious metals and stones. 

[Crafting](./strive-core.md#projects):
* [Objet d'art](strive-core.md#general-assets)
* [Jewelry](#general-assets)

#### Leatherworking (Agi/Wit)
The ability to create leather objects. 

[Crafting](./strive-core.md#projects):
* [Light Armor](#light-armor) (1x)

#### Masonry (Str/Tough)
The ability to shape stone to craft predominantly stone-based things. 

[Crafting](./strive-core.md#projects)

#### Rune-Smithing (Arc/Wit)
The ability to carve [Magic Runes](#runes) and embed them in arcane devices.

The Level of this Skill dictates the maximum [Intensity](#spell-intensity-si) of the respective magic the carved rune can hold. The number of Hits achieved in a Test then sets the actual Level the rune will hold, but limited by the maximum. 

[Crafting](./strive-core.md#projects):
* [Rune](#runes) (1x)
* [Magic Recorder](#general-assets) (1x)

#### Shield-Making (Str/Wit)
The ability to make shields from conventional materials, such as wood and metal. 

[Crafting](./strive-core.md#projects):
* [Light Shield](#light-shield) (1x)
* [Medium Shield](#medium-shield) (1x)
* [Heavy Shield](#heavy-shield) (1x)

#### Tanning/Skinning (Agi/Tough)
Taking the hide off a creature unDamaged. 

[Crafting](./strive-core.md#projects)

#### Weapon Smithing (Str/Wit)
The ability to make weapons from metal. 

[Crafting](./strive-core.md#projects):
* [Axe](#axe) (1x)
* [Crusher](#crusher) (1x)
* [Light Blade](#light-blade) (1x)
* [Long Blade](#long-blade) (1x)
* [Polearm](#polearm) (1x)
* [Asset Socket](#sockets-in-assets) (but only for weapons)

At Level `4+`, you may also craft the following:
* At the cost one `-1 Q`, it is possible to add each of the following to a weapon (the weapon **must** have at least `Q 2`):
  * [Serrated](./strive-core.md#serrated)
  * [Poison-Chamber](./strive-core.md#poison-chamber)

At Level `5+`, you may also craft the following:
* [Chained-Blade](#chained-blade) (1x)
* [Firearm](#firearm) (1x)

#### Woodcarving (Agi/Agi)
Creating small things from carved wood. 

[Crafting](./strive-core.md#projects):
* [Objet d'art](strive-core.md#general-assets) (1x)

### Special Skills
The Skills listed in this chapter cannot be learned *by just anyone*. Special requirements are made of those who aspire to learn them.

#### Psionics (Arc/Wit)
A psionic awareness grants access to supernatural abilities beyond those of mere magics. See also [The Veil](#the-veil). 

The psion may choose how much they wish to open up to The Veil. This is represented by their Openness, abbreviated as **OPN**. The OPN they choose may be at most their Level in Psionics. 

* Obvious: The psion's eyes glow with the inscrutable light of the stars, when they use their psionic abilities.
* Prerequisites:
  * Wit `5+` OR innate.
  * Arcana `5+` OR innate.
  * An event that causes a psychic awakening. Consult your GM. 

| Level | Name                 | AP | Distance | Ob                              | Veil Degradation | Effect(s)                      |
| ----- | -------------------- | -- | -------- | ------------------------------- | ---------------- | ------------------------------ |
| 0     | Emotional Connection | 1  | OPN * 10 | Opposed by Self-Control - OPN   | OPN * 2          | Read and/or alter another creature's emotional state. |
| 0     | Telekinesis          | 2  | OPN * 5  | Opposed by Self-Control - OPN   | OPN * 2          | Force move a ST by `OPN * 2`. |
| 0     | Telepathy            | 1  | OPN * 15 | OPN                             | OPN * 2          | **Concentration (1)**: Communicate wordlessly with `OPN` targets. Language barriers do not apply to this form of communication. |
| 0     | Slow Down            | 2  | OPN * 6  | OPN                             | OPN * 2          | **Concentration (2)**: Up to `OPN` targets are slowed. They move `-2` Fields per AP spent! |
| 1     | Repulse              | 1  | 20       | OPN                             | OPN * 3          | **Reaction**: Upon having been Attacked successfully, repulse your Attacker psionically. They are force moved backwards by `OPN * 2`. |
| 1     | Levitate             | 1  | OPN * 6  | OPN                             | OPN * 3          | **Concentration (3)**: Cause yourself or one other ST of choice, within *distance* to levitate up to `OPN * 6` Fields above the ground. |
| 1     | "Vanish"             | 1  | OPN * 6  | OPN                             | OPN * 4          | **Concentration (3)**: Cause up to `OPN` targets of choice, within *distance* to become *unperceivable* to `OPN` other targets of choice, within distance. |
| 3     | Veil Hop             | 3  | OPN * 3  | OPN                             | OPN * 5          | Cause a dimensional rift to open and swallow a ST of choice, which another rift releases at a location of your choosing, a moment later. |
| 3     | Join The Veil        | 2  | OPN * 3  | Opposed by Self-Control - OPN   | OPN * 3          | Shroud a ST in the inscrutable darkness of The Beyond. They become [Terrified](strive-core.md#terrified) of the psion and [Marked](./strive-core.md#marked). |
| 4     | Try Again            | 1  |          |                                 | 25               | **Reaction**: When you or someone else resolves a Test, create a minute overlap of timelines, and displace a snippet of your own timeline with a hopefully better one. You or they must now repeat the Test. The new result is final. This can only be attempted once for a given Test. |

**Rituals**

| Level | Name                 | Time Increment | Ob                              | Veil Degradation | Effect(s)                      |
| ----- | -------------------- | -------------- | ------------------------------- | ---------------- | ------------------------------ |
| 4     | Memory Re-write      | 3 Hours        | Opposed by Self-Control - OPN   | OPN * 3          | Re-write the memory of a ST, up to `OPN * 3` Fields away. Make them forget, or implant in them a memory they never had. |

## List of Magic Schools
The capabilities of the various magic schools are described by the [Expertise](./strive-core.md#expertise) associated with each of them. The concrete effects are kept vague on purpose, to allow a certain freedom when choosing how the magic is expressed. But the intensity or strength of a casting is tied to the Level of the [Magic School Skill](#magic-school--school---attribute-). 

The Levels noted for each magic school represent the effects a mage can achieve, when casting that particular type of magic. Stronger effects generally require a higher Level. 

See also [Testing Magic](#testing-magic). 

In all the following tables, note the following:
* Replace *SI* with the chosen [Spell Intensity](#spell-intensity-si). 
* *Level* is the prerequisite Level of the Magic School Skill, at which a given spell becomes available for use. 
* Whenever distances and radii are concerned, a mage may always choose a *shorter* distance or radius. For example, a `SI * 2` radius definition, sets the **maximum**. The radius may be **at most** this large, but can also be smaller, if the mage so chooses. 
* Whenever the effect is unleashed in a cone, then at every point it has traveled, it is as wide as far as it has traveled. So for example, at `2` Fields distance, it is `2` Fields wide. At `3` Fields distance, it is `3` Fields wide. 

### Aeromancy (Arc/Agi)
The control of air, to create and change its flow, for benefit and detriment. 

| Level | Name                 | AP | Distance      | Ob          | Effect(s)                      | Backfire Effect(s) |
| ----- | -------------------- | -- | ------------- | ----------- | ------------------------------ | ------------------ |
| 0     | Wind Tunnel          | 2  | `SI * 3`      | `SI`        | Conjure up a stream of air, that [Force Moves](strive-core.md#forced-movement) all creatures and objects of Bulk less than `SI * 2` in its direction, by `SI * 3` Fields. This gust originates from you. The wind tunnel can also point up, down or any other direction. Can clear away gases and the like. | You lose control and are tossed `SI * 3` Fields in a random direction! |
| 0     | Wind Lance           | 2  | `SI * 3`      | `Opposed`   | Hurl a directed, compacted bolt of air towards a ST. Upon impact, creates a loud whipping noise. <br> `≤ 1`: `2 + SI` Bludgeoning <br> `= 2`: `5 + (SI * 2)` Bludgeoning <br> `≥ 3`: `10 + (SI * 2)` Bludgeoning | The Attack is launched in a random direction, instead. |
| 1     | Breathing Bubble     | 2  | `1`           | `SI`        | **Concentration (1)**: Form a stationary bubble of clean air, in a `SI * 2` Fields AoE diameter. | The air is displaced from your lungs for `1` Round, making you unable to speak and you suffer `+1` [Strain](./strive-core.md#stamina--strain)! |
| 2     | Vacuumize            | 2  | `8`           | `SI`        | **Concentration (2)**: Drive all air out of a stationary `SI * 2` Field AoE radius. All creatures caught in the anti-air bubble start suffocating, as all air is driven from their lungs. They suffer `+1` [Strain](strive-core.md#stamina--strain) at the start of every Turn. | The air around you is displaced, instead of the spot of their choosing. The effect lasts `1` Round and you cannot concentrate on any other spell, for as long as it lasts. |
| 3     | Crushing Compression | 2  | `SI * 6`      | `SI`        | Compress the air around a ST, crushing it with `SI * 5` points of Bludgeoning Damage. | The air compresses around you instead. |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 4     | Tornado              | 1 Hour         | `SI`        | 1+         | **Concentration (3)**: Call forth a tornado, up to `SI * 6` Fields away, and control its movements. It is up to `SI` AoE radius wide and tall, and can displace creatures and objects up to `SI * 2` Bulk, throwing them up to `SI * 2` Fields far, in a random direction. The tornado can clear away gases and the like. | The Tornado forms, but you lose control. It moves unpredictably and randomly. | The air displaces in a `SI * 2` radius around you. Everyone in the AoE is sucked into the vaccuum, which they cannot escape from, for `SI` Rounds. Every turn, they suffer `4` Pure Damage and `+1` [Strain](./strive-core.md#stamina--strain) as they suffocate! |

### Artificing (Arc/Wit)
The setting of arcane traps and creation of arcane artifacts and materials. Can also serve to gather rough information about a magical object. A Test of this Skill, at Ob equal to the chosen SI, may reveal the kind of magic that the object holds, how it might be triggered or how it might manifest. 

[Crafting](./strive-core.md#projects):
* [Arcane Engine](#arcane-engine) (1x)
* [Asset Socket](#sockets-in-assets)
* [Magic Recorder](#general-assets) (1x)
* [Magic Scroll](#magic-scrolls) (1x)

| Level | Name                 | AP | Distance                | Ob                             | Effect(s)                      | Backfire Effect(s) |
| ----- | -------------------- | -- | ----------------------- | ------------------------------ | ------------------------------ | ------------------ |
| 0     | Place Arcane Charge  | 2  | `1`            | `SI`                 | Focus arcane energy on a point in hand's reach. The surface begins to glow and become magically receptive. Any other spell that is then cast at the same spot, fills the arcane charge. A trigger defined by you will then unleash the stored spell. Note only simple triggers are possible. The charge cannot make distinctions like friend or foe. Example triggers: on touch, on detection of movement in front of the charge, on detection of sound, on the utterance of a specific word. The arcane charge lasts `SI * 4` hours. After that, it harmlessly dissipates. The charge is stationary - it cannot be moved. For every `3 SI` of the Arcane Charge, the spell it holds may be `+1 SI` stronger. | The arcane charge becomes unstable. Roll a `D4` to determine in what way. On a `1`: the stored spell loses half (RD) its `SI` in strength. `2`: the charge triggers in `1D10` minutes. `3`: the charge now only triggers on touch. `4`: the stored spell is overriden. Instead, upon triggering, the charge now emits an excruciatingly loud noise. |
| 0     | Imitate Arcane Echo  | 2  | `10`           | `SI`                 | Draw from a [Magic Echo](#magic-echoes) located up to `10` Fields away and re-new it, casting it again at SI `+1`. This can only be done once per Echo and cannot be used to re-cast *this* spell. The Echo is destroyed by this action. | You suffer the full Backfire of the spell that was imitated. |
| 1     | Elemental Shield     | 2  | `1`            | `SI`                 | **Concentration (2)**: Arcane energy envelops your skin, to counter one specific element of your choosing. You or a ST of your choice, within hand's reach, suffer `SI * 2` less Damage of that element's type of Damage. Available elements are: [Acid, Burning, Electrical, Freezing, Poison](./strive-core.md#damage-types). | You instead become vulnerable to the element you chose, causing you to take twice as much Damage from it! This effect lasts `2` Rounds. |
| 1     | Slag Bomb            | 2  | `6 + SI`       | `SI`                 | Cause `+SI` [Arcane Slag](#arcane-overheat--slag) to all targets within a `3` Field AoE radius at a spot of your choosing. | Instead of the intended spot, the Slag Bomb detonates right in your face. |
| 1     | Detonate Slag        | 2  | `6 + SI`       | `SI`                 | Remove `SI` points of [Arcane Slag](#arcane-overheat--slag) from a ST, within reach and cause them to explode with arcane energy, dealing `N * 4` points of Pure Damage to the ST, and `N` points of Pure Damage to all adjacent creatures behind it, where *N* is the number of [Arcane Slag](#arcane-overheat--slag) points that were actually removed. | Instead of the intended target's, your own [Arcane Slag](#arcane-overheat--slag) detonates! |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 4     | Echo-Chamber         | 1 Hour         | `SI`        | 1+         | **Concentration (2)**: All Magic Echoes may be freely re-cast at full strength in a `SI * 5` Field radius. | In the wake of every Magic Echo an Arcane Disturbance forms, which lasts `2` Rounds and causes `+1` Arcane Slag to all who stand within it every Turn. | Ancient Magic Echoes are re-forged and overwhelm you, causing `SI * 5` Pure Damage. |

### Alteration (Arc/Wit)
The alteration of physical things, to change their shape and purpose. And the ability to transform yourself, temporarily. 

| Level | Name                 | AP | Distance       | Ob              | Effect(s)                      | Backfire Effect(s) |
| ----- | -------------------- | -- | -------------- | --------------- | ------------------------------ | ------------------ |
| 0     | Arm Blade            | 2  |                | `SI`            | **Concentration (1)**: Change your arm into a sharp blade of bone. All unarmed Attacks may now deal an additional `SI * 5` Slashing Damage. | You suffer a random mutation, instead! |
| 0     | Shape Earth          | 2  | `SI * 3`       | `SI`            | Cause earth in a `SI * 2` Field AoE radius, at a spot of the mage's choosing to change shape, as the mage wills it. The shape cannot exceed the radius in size. Could be used to create or tear down an earthen wall, close up a door way, quickly create a trench and so on.<br>If the shaped earth would cause a creature to be crushed, it may stop the earth with an Opposed Strength Test at Ob equal to your chosen SI. Every additional creature being crushed can [assist in the Test](./strive-core.md#providing-assistance). If its Test fails or it cannot resist, it will be pushed aside and suffer `SI * 4` Bludgeoning Damage. | Instead of the intended shape, the earth takes on an "inverse" form of what they want. If they wanted a wall, they get a trench. If they wanted a stair leading up, they get one leading down, and so on. |
| 1     | Wings                | 2  |                | `SI`            | **Concentration (2)**: Grow wings! You may now fly up to `SI * 5` Fields high at a speed of `SI * 2` Fields per AP spent. | You suffer a random mutation, instead! |
| 1     | Feel the Shape       | 1  | `SI * 20`      | `SI`            | Place a hand to a surface. You can feel the faintest vibrations and reverberations within and beneath. Can be used to detect underground caves and structures and imprecisely detect the movements of creatures along a given surface, such as the ground. | You become numb and cannot feel anything for `2` Rounds. `-1D` to all Tests and `-1` [Stamina](./strive-core.md#stamina--strain) |
| 2     | Earth Spike Trail    | 3  | `SI * 3`       | `SI`            | Cause spikes of earth to shoot out of a surface that you can lay your hands on. Everyone caught in a straight AoE line of up to `SI * 3` Fields in length, originating from you, suffers `SI * 3` points of Piercing Damage. The area of the spikes is then considered Difficult Terrain. The spikes crumble after `1` Round. | You lose control and the spell unleashes in a random direction. |
| 2     | Aspect of the Bull   | 2  |                | `SI`            | **Concentration (3)**: Grow bull horns and bestial legs! You may now run at a speed of `4 + SI` Fields per AP spent. You may now charge at targets and gore them for `SI * 3` points of Piercing Damage, but you must run at least `2` Fields in order to make use of this ability. | You suffer a random mutation, instead! |
| 4     | Wereshape            | 3  |                | `3`             | **Concentration (3)**: Assume a were-beast shape. See the were-beasts below. Your Attributes will be modified as noted on each were-beast shape and you gain the Skills noted on them as **additional, temporary Skills**. You cannot advance those temporary Skills, but you do gain [XP](./strive-core.md#experience-points-xp) every time you use them! | Instead of transforming, your body goes into shock! You are [Stunned](./strive-core.md#stunned)! |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 0     | Alter Shape          | 10 Minutes     | `SI`        | 1+         | A ST **object** is altered as you desire, **permanently**. Your Ob and SI depend on the complexity and size of the re-shaping. Ob `2` for simple and small, `3` for tricky and medium, `4` for complex and large and `5+` for very complex and very large alterations. Consult your GM! | The shape is altered as intended, but has some flaw or aberration. Consult your GM! | The object arcanically melts. |
| 2     | Alter Flesh          | 1 Hour         | `SI`        | 1+         | A ST **creature** is altered as you desire, **permanently**. Your Ob and SI depend on the complexity and size of the re-shaping. Ob `2` for simple and small, `3` for tricky and medium, `4` for complex and large and `5+` for very complex and very large alterations. You may use this Ritual to remove `SI` Mutations from a target. Consult your GM! | In addition to the intended alteration, a random [Mutation](./strive-core.md#list-of-mutations) occurs! | You suffer `+3` random Mutations! |
| 4     | Shatter Earth        | 2 Hours        | `SI`        | 1+         | Make earth and rock tremble and shatter in a `SI * 4` Fields radius or `SI * 8` Fields line, up to `SI * 10` Fields away. Can be used to create massive sinkholes and make fortifications crumble. | Half of the AoE, instead of shattering the earth, re-shapes it. Roll `1D4`: On a `1`: The earth transforms into a solid sphere. On a `2`: The surface of the area becomes a thorny ridge of spear-like spikes. On a `3`: The earth forms into a tunnel. On a `4`: The earth rises to form a solid plateau. | You suffer `+3` Bludgeoning Injuries as the tremors rattle your innards! |

#### Werewolf-Shape
A bipedal wolf armed with wicked claws and deadly teeth!

Attributes: `+2` Agi, `+3` Str, `+1` Tough, `-2` Wit; Below, *Level* is the Level of the Skill you get.

| Skill                | Level | AP | Ob          | Description <br> Damage                |
| -------------------- | ----- | -- | ----------- | -------------------------------------- |
| Bite (Agi /Str)      | 3     | 2  | Opposed     | Bite a ST. <br> `≤ 1`: `4` Piercing <br> `= 2`: `6` Piercing <br> `≥ 3`: `8` Piercing |
| Rend (Agi/Str)       | 4     | 2  | Opposed     | Tear a ST to shreds! <br> `≤ 1`: `Str + 3` Slashing; `+1` [Bleeding](./strive-core.md#bleeding) <br> `= 2`: `Str + 4` Slashing; `+2` [Bleeding](./strive-core.md#bleeding) <br> `≥ 3`: `Str + 6` Slashing; `+3` [Bleeding](./strive-core.md#bleeding) |

#### Werebear-Shape
A bipedal bear armed with terrifying claws and protected by a mass of muscle!

Attributes: `-1` Agi, `+4` Str, `+3` Tough, `-2` Wit; Below, *Level* is the Level of the Skill you get.

| Skill                | Level | AP | Ob            | Description <br> Damage          |
| -------------------- | ----- | -- | ------------- | -------------------------------- |
| Rend (Agi/Str)       | 3     | 2  | Opposed       | Tear a ST to shreds! <br> `≤ 1`: `Str` Slashing <br> `= 2`: `Str + 2` Slashing <br> `≥ 3`: `Str + 4` Slashing |
| Bear-Hug (Tough/Str) | 4     | 2  | Opposed + 1   | Bear-hug and squeeze the life out of a ST, who is considered [Grappled](./strive-core.md#grappled)! <br> `≤ 1`: `Str * 2` Bludgeoning <br> `= 2`: `(Str * 2) + 2` Bludgeoning <br> `≥ 3`: `(Str * 2) + 4` Bludgeoning |

### Cryomancy (Arc/Arc)
The summoning and control of ice. Cryomancer's can freeze things, so they're heavier and harder to break. 

| Level | Name                  | AP | Distance      | Ob                           | Effect(s)                      | Backfire Effect(s) |
| ----- | --------------------- | -- | ------------- | ---------------------------- | ------------------------------ | ------------------ |
| 0     | Freezing Touch        | 2  | `1`           | `Opposed - SI`               | A fist-sized spot on a ST, in hand's reach, freezes over and deals `SI * 3` points of Freezing Damage. Causes `+1` [Frostbitten](./strive-core.md#frostbitten) | You are affected, instead. |
| 1     | Cold Finger Gun       | 2  | `SI * 5`      | `Opposed`                    | Shoot an ice spike at a ST from your hand. <br> `≤ 1`: `2 + SI` Freezing; `+1` [Frostbitten](./strive-core.md#frostbitten) <br> `= 2`: `6 + SI` Freezing; `+2` [Frostbitten](./strive-core.md#frostbitten) <br> `≥ 3`: `10 + SI` Freezing; `+3` [Frostbitten](./strive-core.md#frostbitten) | The Attack is launched in a random direction, instead. |
| 2     | Ice Shape             | 2  | `SI * 5`      | `SI`                         | Turn humidity into ice, in the shape of your choosing, in an AoE radius of up to `SI` Fields. | You suffer `+1` [Frostbitten](./strive-core.md#frostbitten)! |
| 3     | Ice Armor             | 1  |               | `SI`                         | **Reaction**: Upon you or an adjacent target being successfully Attacked, turn the surrounding humidity into armor, that absorbs up to `SI * 3` points of Damage, before shattering immediately afterwards! The Damage the armor absorbs, is the Damage you do not suffer! | You suffer `+1` [Frostbitten](./strive-core.md#frostbitten)! |
| 3     | Ice Heart             | 3  |               | `SI`                         | **Concentration (2)**: Up to `SI` MST are protected from the cold and its effects. They do not suffer any Frostbitten and `SI * 2` less Freezing Damage. | You suffer `+1` [Frostbitten](./strive-core.md#frostbitten)! |
| 4     | Rooting Freeze        | 3  | `SI * 5`      | `SI + 1`                     | A spot of your choosing freezes over. Anyone caught within the AoE radius of up to `SI * 3` Fields will be frozen to the spot and thus [Rooted](./strive-core.md#rooted) and also suffer <br> `≤ 1`: `SI * 2` points of Freezing Damage. <br> `= 2`: `SI * 3` points of Freezing Damage. <br> `≥ 3`: `SI * 4` points of Freezing Damage. <br> They can break free via a successful [Strength](./strive-core.md#strength-str) Test at Ob `SI`. Or wait, until the ice thaws, which, under normal conditions, will take `2` Rounds. | The spot beneath your own feet is affected, instead. |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 4     | Blizzard             | 3 Hours        | `SI`        | 1+         | **Concentration (3)**: Cause a freezing blizzard in a `SI * 10` Fields radius, up to `SI * 10` Fields away. All creatures caught in the blizzard suffer `+1` [Frostbitten](./strive-core.md#frostbitten) per Tick and suffer `SI * 2` Freezing Damage. | Pockets form within the blizzard, within which its effects are nullified. | You are frozen solid for `SI` Rounds, rendering you [Rooted](./strive-core.md#rooted) and [Stunned](./strive-core.md#stunned)! |

### Demonology (Arc/Wit)
The study, summoning and control of [Demons](#demons) - as far as they *can* be controlled. 

| Level | Name                  | AP | Distance      | Ob                           | Effect(s)                      | Backfire Effect(s) |
| ----- | --------------------- | -- | ------------- | ---------------------------- | ------------------------------ | ------------------ |
| 0     | Dominate Demon        | 2  | `9 + SI`      | `Opposed by Toughness`       | **Concentration (1)**: Bind a Demon to your will. An ethereal magical chain forms a bond from you to it. The Demon can no longer act independently and will follow every command you give to the letter, but is only capable of *simple* commands, like 'kill that', 'go there', 'fetch that' and so on. The Demon can only distance itself from you by up to `30` Fields. Any farther, and the ethereal chain flickers and breaks. | You are instead bound to the Demon's will, for `1D3` Rounds. |
| 1     | Bolster Demon         | 1  | `SI * 3`      | `SI`                         | Suffer a penalty of `-SI` to one of your Attributes - but only if that Attribute's level is at least `2` - and award a chosen Demon a boon of `+SI` to **all** its Attributes! This effect lasts `SI` rounds. | The Demon **loses** `-SI` points to **all** Attributes, instead! This effect lasts `3` Rounds. |
| 2     | Assimilate Demon      | 1  | `SI * 3`      | `2`                          | Destroy a Dominated Demon in a violent zap of magic, and in doing so, regain HP equal to its `Toughness * 2` and gain a `+1` boon to an Attribute of choice, for `SI` rounds! | Instead of assimilating the Demon, it splits in two! Both halves re-form to a complete form, but each of them now only have half their Attributes and HP! Also, neither copy is Dominated by you, nor overly thrilled by your existence. |
| 3     | Lock Demon            | 3  | `SI * 3`      | `Opposed by Toughness`       | Lock a Dominated Demon into an object. An arcane seal forms across its surface. If the seal is destroyed, the Demon is released. However, it is no longer Dominated and will fully re-awaken in one Round. You have that much time to Dominate it again. | Instead of locking the Demon, it is no longer Dominated and you instead become bound to its will, for `1D3` Rounds. |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 0     | Summon Minor Demon   | 1 Hour         | Determined by Demon | 1+         | Your Ob is your SI. Summon a minor Demon to a chosen location. This requires an [Abyssalite chunk](#abyssalite) the bulk of which depends on the Demon. Note it is not yet Dominated - it may act unpredictably, yet certainly violently. You have one Round to bind it, before it will properly awaken. | A minor Demon also crosses the threshold. Once it awakens in one Round, its blind rage shall be terrible. | You are briefly consumed by the rift to the Demon's world, before it spits you back out. The ordeal causes you `1D10` Pure Damage and `+3` [Strain](./strive-core.md#stamina--strain)! |
| 3     | Summon Major Demon   | 3 Hours        | Determined by Demon | 1+         | Your Ob is your SI. Summon a major Demon to a chosen location. This requires a [Malevite Orb](#malevite), the purity of which depends on the Demon. Note it is not yet Dominated - it may act unpredictably, yet certainly violently. You have one Round to bind it, before it will properly awaken. | A minor Demon also crosses the threshold. Once it awakens in one Round, its blind rage shall be terrible. | You are briefly consumed by the rift to the Demon's world, before it spits you back out. The ordeal causes you `1D10` Pure Damage and `+3` [Strain](./strive-core.md#stamina--strain)! |

### Divination (Arc/Wit)
Catching glimpses of the unknowable and nudging fate. A Divination mage prefers to stay out of harms way - which their power facilitates. 

| Level | Name                       | AP | Distance      | Ob                           | Effect(s)                      | Backfire Effect(s) |
| ----- | -------------------------- | -- | ------------- | ---------------------------- | ------------------------------ | ------------------ |
| 0     | I Saw It Coming            | 1  | `9`           | `SI`                         | **Reaction**: When you or an ally is successfully Attacked, subtract `SI` Hits from the Attacker's roll. This may cause the Attack to fail. | The Attacker instead gains `SI` Hits to their roll! |
| 0     | Direct Success             | 2  | `9`           | `SI`                         | **Reaction**: When an ally rolls a Test, add `SI` dice to it, and raise their Hit Limit by `+1`. | Your ally instead loses `SI` dice! |
| 1     | Boost Project              | 4  |               | `SI`                         | Once a day, boost the Progress of a [Project](./strive-core.md#projects), by `SI * 3` points! | The Project instead loses `SI * 2` points! |
| 2     | Watch Defense              | 4  |               | `SI`                         | **Concentration (2)**: Up to `SI` MST cannot be Watched. |  |
| 2     | Watch                      | 4  |               | `3`                          | Glimpse a short vision of a person or object, no matter where they are. But only your target is clearly visible. Your peripheral vision is blurred and foggy. | The target becomes aware that the winds of magic swirled in agitation around them. They might not know *who* Watched them, but they may figure out *that* they were Watched. |
| 4     | Calamitous Prognostication | 3  | `SI * 3`      | `3`                          | In one Round, something bad happens to a ST. Choose: `1`: Something falls on their head or they stumble and fall prone. `2`: They are mistaken for a foe by their allies or they might mistake their allies for foes. `3`: They drop something they are holding or which is on their person. `4`: The winds of magic are agitated, causing `+1` [Arcane Slag](#arcane-overheat--slag). | You are affected, instead! |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 2     | Look Ahead           | 1 Hour         | `2`         | 1+         | Your Ob is your SI. Glimpse into the future. Causes `+2` [Strain](./strive-core.md#stamina--strain). Consult your GM: <br> `≤ 1`: A momentary glimpse into the immediate future. <br> `= 2`: A brief glimpse of a near future. <br> `≥ 3`: A detailed vision of a *possible* future event. | You glimpse a vision, but you cannot be certain of whether it is the future or past or even from which universe. | Instead of a vision of the future, your mind is brought before the attention of an ancient horror, which overwhelms your senses and sends you into shock! You are [Stunned](./strive-core.md#stunned) for `3` hours! |

### Electromancy (Agi/Arc)
The summoning and control of lightning. Electricity is fairly versatile - it can injure, revive and power or trigger electrical and electronic devices. 

| Level | Name                  | AP | Distance       | Ob                           | Effect(s)                      | Backfire Effect(s) |
| ----- | --------------------- | -- | -------------- | ---------------------------- | ------------------------------ | ------------------ |
| 0     | Shocking Touch        | 2  | `1`            | `Opposed - SI`               | A small area, about the size of your hand is burned on touch by an electrical shock, dealing `SI * 3` points of Electrical Damage to a ST. Causes [Electrified](./strive-core.md#electrified) in the victim. | You are affected, instead. |
| 1     | Shock                 | 2  | `SI * 3`       | `Opposed`                    | An arc of lightning strikes the vulnerable internals of a ST, and may arc around corners, dealing `SI * 4` points of Electrical Damage. Causes [Electrified](./strive-core.md#electrified) in the victim. | You are affected, instead. |
| 1     | Power-Up              | 2  | `SI * 2`       | `SI`                         | An electrical device is powered up for `SI * 5` minutes. | The device breaks or otherwise seizes up and becomes unusable. |
| 2     | Defibrillate          | 2  | `SI * 2`       | `Opposed`                    | An [Unconscious](./strive-core.md#unconscious) ST is jolted back to consciousness! This includes Characters at [Death's Door](./strive-core.md#deaths-door). They still have to succeed Tests to end the [Death's Door](./strive-core.md#deaths-door) Condition. | You are [Stunned](./strive-core.md#stunned) for `1` Round. |
| 4     | UNLIMITED POWER       | 2  | `SI * 5`       | `SI + 1`                     | An AoE cone of lightning spews forth from your finger tips. Up to `SI + 1` targets can be hit with the shock. Causes [Electrified](./strive-core.md#electrified) in the victims. <br> `≤ 1`: `3` Electrical <br> `= 2`: `5` Electrical <br> `≥ 3`: `8` Electrical | You and anyone next to you is affected, instead. |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 2     | Electric Wall        | 10 Minutes     | `SI`        | 1+         | **Concentration (2)**: Creates a wall of pure electricity, up to `SI * 3` Fields in diameter and up to `SI * 3` Fields away. Anything that passes through it is zapped with `SI * 4` Electrical Damage. | Occasionally, gaps form in the wall, which the lightning bends around. | You are struck with lightning that bounces between you and the environment. You suffer `SI * 4` Electrical Damage. |

### Hexing (Arc/Arc)
The casting of curses to weaken others. 

| Level | Name                  | AP | Distance      | Ob                        | Effect(s)                      | Backfire Effect(s) |
| ----- | --------------------- | -- | ------------- | ------------------------- | ------------------------------ | ------------------ |
| 0     | Instill Fear          | 2  | `SI * 5`      | Opposed by `Self-Control` | **Concentration (2)**: [Terrify](strive-core.md#terrified) `SI` MST. | You are affected, instead. |
| 0     | Slow Down             | 2  | `SI * 3`      | Opposed by `Self-Control` | Reduce a ST's [AP](./strive-core.md#action-points-ap) regain per Turn by `-1` for `SI` Turns and reduce their current AP by `-1`. Does not stack. | You are affected, instead. |
| 1     | Weaken                | 2  | `SI * 5`      | Opposed by `Toughness`    | **Concentration (2)**: Cause a ST to take `SI * 2` more points of Damage from a chosen Damage type. | You are affected, instead. The effect lasts for `1` Round and you **cannot** concentrate on any other spell for that duration. |
| 2     | Atrophy               | 2  | `SI * 3`      | Opposed by `Toughness`    | **Concentration (2)**: Weaken a ST's Strength by `SI` Levels. Also, they deal `SI * 2` fewer points of Damage per physical Attack. | You are affected, instead. The effect lasts for `1` Round and you **cannot** concentrate on any other spell for that duration. |
| 2     | Spray Acid            | 2  | `SI * 3`      | `SI`                      | Spray acid in an AoE cone. <br> `≤ 1`: `SI * 2` Acid <br> `= 2`: `SI * 3` Acid <br> `≥ 3`: `SI * 4` Acid | The effect triggers in reverse, pointing the cone straight through you and backwards! |
| 3     | Slag to Acid          | 2  | `SI * 5`      | Opposed by `Toughness`    | Convert the [Arcane Slag](#arcane-overheat--slag) of a ST within reach into acid! They lose `SI` points of [Arcane Slag](#arcane-overheat--slag), which convert into `N * 6` points of Acid Damage, where *N* is the number of [Arcane Slag](#arcane-overheat--slag) points removed! | You are affected, instead! |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 2     | Lumbago              | 1 Hour         | `SI`        | 1 - 1      | Cause a ST to become paralyzed and [Stunned](./strive-core.md#stunned) with pain for `SI` hours. | The effect alternates between hours of pain and hours of normality. | You instead suffer the Lumbago. |
| 3     | Acid Tide            | 1 Hour         | `SI`        | 1+         | Create a tidal wave of acid, up to `SI * 5` Fields in diameter and send it up to `SI * 10` Fields far. It causes `SI * 3` Acid Damage to all it touches. The acid remains once settled and can be used to fill pits and trenches. | The Ritual loses half its SI. | The acid forms in a tornado around you and sucks all within the AoE into it, for `SI` Rounds! |

### Hydromancy (Agi/Arc)
The control of directly accessible water. Blood and creatures cannot be affected by this school. 

Contact with **magically fouled water** will always cause [Illnesses](./strive-core.md#illness)! Fortunately, fouled water does not mix with pure water. But it also cannot be purified - it is, under normal circumstances, **irreversibly** fouled! 

| Level | Name                 | AP | Distance      | Ob                        | Effect(s)                      | Backfire Effect(s) |
| ----- | -------------------- | -- | ------------- | ------------------------- | ------------------------------ | ------------------ |
| 0     | Alter Liquid         | 2  | `SI * 5`      | `SI`                      | Change a non-blood body of liquid in up to a `SI * 3` Field AoE radius to change into pure water, acid or poison. | The liquid instead evaporates. |
| 0     | Shape Water          | 2  | `SI * 5`      | `SI`                      | **Concentration (1)**: Cause water in a `SI * 3` Field diameter or line to assume any shape you desire. | You lose control and the water instead becomes hyper-dense and shoots bullet-like droplets in every direction! All in a `SI` Field radius around the intended spot suffer `SI * 2` Piercing Damage. |
| 1     | Fluid Whip           | 2  | `SI * 3`      | `Opposed`                 | Cause a fluid to lash out at a ST, like a whip. <br> `≤ 1`: `SI * 4` Slashing <br> `= 2`: `SI * 6` Slashing <br> `≥ 3`: `SI * 8` Slashing | You lose control and the whip strikes in a random direction! |
| 2     | Harden Fluid         | 2  | `SI * 3`      | `SI`                      | **Concentration (1)**: Cause a fluid in an AoE diameter or line of up to `SI * 5` Fields to become as solid as rock and sturdy enough to walk on and prevent all movement hrough it. | You lose control and the water instead gets sucked onto your body, where it hardens, rendering you [Rooted](./strive-core.md#rooted) for `3` Rounds! |
| 2     | Water Bullet         | 2  | `SI * 5`      | `Opposed`                 | Cause a fluid to become hyper-dense and shoot towards a ST, like a bullet. <br> `≤ 1`: `SI * 5` Piercing <br> `= 2`: `SI * 6` Piercing <br> `≥ 3`: `SI * 7` Piercing | You lose control and the bullet shoots in a random direction! |
| 3     | Desiccate            | 2  | `SI * 5`      | `Opposed`                 | Draw the water right out of a ST! They suffer `+3` [Strain](./strive-core.md#stamina--strain) and `SI * 2` Pure Damage. Only works on bodies that actually contain water. | You are affected, instead! |
| 3     | Explosive Evaporation| 3  | `SI * 10`     | `SI`                      | Cause non-blood liquid in a `SI` Field AoE diameter to instantaneously evaporate, separating out the hydrogen, some of which explodes, dealing `SI * 3` Bludgeoning Damage! | You are instead Desiccated! |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 2     | Conjure Rain         | 10 Minutes     | `SI`        | 1+         | **Concentration (1)**: Cause rain to fall in an AoE diameter or line of up to `SI * 10` Fields, up to `SI * 10` Fields away. | Foul water rains from the sky! Anyone caught in it will suffer an [Illness](./strive-core.md#illness)! | Water is drawn from your body and you dehydrate dangerously. You suffer `+3` [Strain](./strive-core.md#stamina--strain) and `6` Pure Damage. |
| 2     | Conjure Fog          | 10 Minutes     | `SI`        | 1+         | **Concentration (1)**: Cause fog to form in an AoE diameter or line of up to `SI * 10` Fields, up to `SI * 10` Fields away. The fog imposes a `-2` penalty to all Tests through or within it that rely on sight. | The fog forms, but has pockets of within it where there is no fog, at all. | Water is drawn from your body and you dehydrate dangerously. You suffer `+3` [Strain](./strive-core.md#stamina--strain) and `6` Pure Damage. |

### Illusion (Arc/Awar)
Creation of non-physical influences on the senses. That includes images, sounds and odors. The illusions cannot cause direct harm, although they can drive an individual to acts that may put them in danger. 

| Level | Name                 | AP | Distance       | Ob                        | Effect(s)                      | Backfire Effect(s) |
| ----- | -------------------- | -- | -------------- | ------------------------- | ------------------------------ | ------------------ |
| 0     | Stationary Illusion  | 2  | `SI * 10`      | `SI`                      | **Concentration (1)**: Create a stationary illusory image, sound and/or smell in a radius of up to `SI * 3` Fields. The illusion can be debunked, with an [Observation](./strive-core.md#observation-awarawar) Test at Ob equal to `SI + 1`. | You lose control and your worst fear manifests in front of you! You become [Terrified](./strive-core.md#terrified) of this errant illusion, for `1` Round! |
| 0     | Disguise             | 2  | `10`           | `SI`                      | **Concentration (2)**: Up to `SI` MST creatures' appearance, sound of voice, even smell, is changed as you desire. Note this is only an illusion and represents no *actual* change! The illusion can be debunked, with an [Observation](./strive-core.md#observation-awarawar) Test at Ob equal to `SI + 1`. | You lose control and instead of the intended change, the creatures change into your worst fear! You become [Terrified](./strive-core.md#terrified) of them, for `1` Round! |
| 1     | Illusory Duplicates  | 2  | `SI * 3`       | `SI`                      | **Concentration (2)**: `SI` number of illusory copies of a ST emerge. The distracting images move around the the ST and each of them makes it `+1` Ob harder to hit the ST. Every time the ST is Attacked, one of the illusory duplicates is removed, and its Defensive boon with it. The number of illusory duplicates at the time you are Attacked equals the Defensive Ob boon you get. When no duplicates remain, the spell ends automatically. | Instead of making it harder to hit the ST, the illusory duplicates are faulty and easily debunked. But they are distracting to the ST, making it `-1` Ob easier to hit them! |
| 2     | Conceal              | 3  | `SI * 3`       | `SI`                      | **Concentration (3)**: Up to `SI` targets become invisible. The light bends around them, but doesn't make them ethereal. | You lose control and instead of becoming invisible, a terrible noise emanates from you and your targets, for `SI` Rounds! |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 3     | Fake World           | 1 Hour         | `SI`        | 1+         | **Concentration (3)**: Create a stationary illusion of image, sound and smell in a radius of up to `SI * 10` Fields around you. The illusion is flawless and can only be debunked with an Observation Test at Ob `SI + 1`. | The illusion is faulty in places. | Your worst fears manifest, haunting and [Terrifying](./strive-core.md#terrified) you for `SI` Rounds. |

### Pyromancy (Arc/Arc)
The summoning and control of fire. 

| Level | Name                 | AP | Distance       | Ob                        | Effect(s)                      | Backfire Effect(s) |
| ----- | -------------------- | -- | -------------- | ------------------------- | ------------------------------ | ------------------ |
| 0     | Burning Touch        | 2  | `1`        | `Opposed - SI`            | A controlled flame erupts and stays in your hand, inflicting `SI * 3` points of Burning Damage and `+1` [Immolated](./strive-core.md#immolated) on touch, to a ST. | You are affected, instead. |
| 1     | Flame Whip           | 2  | `SI * 3`   | `Opposed`                 | Lash out at a ST with a whip made of pure fire. <br> `≤ 1`: `SI * 2` Burning; `+1` [Immolated](./strive-core.md#immolated) <br> `= 2`: `SI * 4` Burning; `+2` [Immolated](./strive-core.md#immolated) <br> `≥ 3`: `SI * 6` Burning; `+3` [Immolated](./strive-core.md#immolated) | You lose control and the whip lashes out in a random direction, instead! |
| 1     | Imbue Flame          | 2  | `SI * 3`   | `SI`                      | **Concentration (1)**: Cover an object in flames that do not burn it! All Attacks made with that object deal an additional `SI * 2` points of Burning Damage! | The flames *do* consume the object they cover! The object *can* still be carried or wielded, but will deal `SI * 2` points of Burning Damage to whoever does, at the start of their every Turn! |
| 2     | Cone of Fire         | 3  | `SI * 2`   | `SI + 1`                  | Shoot a burst of fire in an AoE cone. <br> `≤ 1`: `SI * 2` Burning; `+1` [Immolated](./strive-core.md#immolated) <br> `= 2`: `SI * 4` Burning; `+2` [Immolated](./strive-core.md#immolated) <br> `≥ 3`: `SI * 6` Burning; `+3` [Immolated](./strive-core.md#immolated) | The effect triggers in reverse, pointing the cone backwards, through your face. |
| 3     | Fire Ball            | 2  | `SI * 15`  | `SI`                      | Form a large ball of flame between your hands, ready to be flung at a target location, affecting an AoE radius of `SI` Fields. <br> `≤ 1`: `SI` Burning; `+1` [Immolated](./strive-core.md#immolated) <br> `= 2`: `SI * 2` Burning; `+1` [Immolated](./strive-core.md#immolated) <br> `≥ 3`: `SI * 3` Burning; `+2` [Immolated](./strive-core.md#immolated) | The fire ball instead launches in a random direction, impacting with the first obstacle it comes across! |
| 3     | Flame Armor          | 1  |               | `SI`                         | **Reaction**: Upon you or an adjacent target being successfully Attacked, engulf yourself or them in flames, that burst forth and absorb up to `SI * 3` points of Damage. | You suffer `+1` [Immolated](./strive-core.md#immolated)! |
| 4     | Flame Jet            | 3  | `SI * 3`   | `SI + 1`                  | **Concentration (3)**: A steady stream of flame shoots from your hands, dealing `SI * 2` points of Burning Damage and inflicting `+1` [Immolated](./strive-core.md#immolated) to anything caught by it, in a straight AoE line. | The line of fire erupts backwards, through you! This lasts `1` Round and you **cannot** concentrate on any other spells in the meantime! |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 5     | Rain of Fire         | 3 Hours        | `SI`        | 1+         | **Concentration (4)**: Fire rains from the sky in a `SI * 10` Field radius, up to `SI * 15` Fields far away. Everything caught in the falling flames and sparks catches fire, suffering `SI * 3` Burning Damage and `+1` [Immolated](./strive-core.md#immolated) Condition! | The blanket of firery precipitation has holes. | You are immolated, suffering `SI * 3` Burning Damage and `+3` [Immolated](./strive-core.md#immolated) Condition! |

**Phenomena**

| Level | Name                 | AP | Action /<br> Reaction | Effect(s)                      |
| ----- | -------------------- | -- | --------------------- | ------------------------------ |
| 0     | Harmful Flame        | 2  | Action                | Create a flame. It creates light in a `SI * 2` Squares radius AoE sphere.<br>`≤ 1`: `SI * 2` Burning; `+1` [Burning](./strive-core.md#burning) <br> `= 2`: `SI * 3` Burning; `+1` [Burning](./strive-core.md#burning) <br> `≥ 3`: `SI * 4` Burning; `+2` [Burning](./strive-core.md#burning) |
| 1     | Attached Flame       | 2  | Action                | Create and attach a flame to something. Attacks wit it may deal an additional `SI * 2` Burning Damage. Whatever the flame is attached to, doesn't get burned by it. It creates light in a `SI` Squares radius AoE sphere. |
| 1     | Protective Flame     | 1  | Action / Reaction: When you or an ally is Attacked | Create and attach a flame to something, shielding the target from `SI * 3` points of Damage from magical sources. Whatever the flame is attached to, doesn't get burned by it. It creates light in a `SI` Squares radius AoE sphere. |

### Restoration (Arc/Awar)
The mending of the body and mind.

| Level | Name                 | AP | Distance   | Ob                           | Effect(s)                      | Backfire Effect(s) |
| ----- | -------------------- | -- | ---------- | ---------------------------- | ------------------------------ | ------------------ |
| 0     | Treating Touch       | 2  | `1`    | `Injury Ob - SI`             | An [Injury](./strive-core.md#injury) of a ST of your choosing, in hand's reach, is magically healed and removed. Only one such treatment can safely be made, per creature, every `6` hours. If a treatment is made before the waiting time is up, roll a `D6` - a `1` will cause the patient to suffer a mutation, while a `2` through `5` will cause them and you `+2` [Arcane Slag](#arcane-overheat--slag). A `6` is lucky and will cause no negative effects. <br> `≤ 1`: Also restores `SI * 2` [HP](./strive-core.md#health-points-hp) <br> `= 2`: Also restores `SI * 3` [HP](./strive-core.md#health-points-hp) <br> `≥ 3`: Also restores `SI * 4` [HP](./strive-core.md#health-points-hp) | You suffer `SI * 2` points of Pure Damage. |
| 2     | Clear Mind           | 2  | `SI 3` | `2`                          | Removes the [Terrified](strive-core.md#terrified), [Jealous](strive-core.md#jealous), [Pacified](./strive-core.md#pacified), [Marked](./strive-core.md#marked) and [Stunned](./strive-core.md#stunned) Conditions from a ST in reach. | You become [Stunned](./strive-core.md#stunned)! |
| 2     | Life Leech           | 2  | `1`    | Opposed by `Toughness`       | Draw the life from a ST creature. Deals Damage while healing the your own [HP](./strive-core.md#health-points-hp) for the same amount. May transfer `SI` points of [Bleeding](./strive-core.md#bleeding) or [Poisoned](./strive-core.md#poisoned) to the Damaged creature, if you so choose. <br> `≤ 1`: `SI * 2` Pure <br> `= 2`: `SI * 3` Pure <br> `≥ 3`: `SI * 4` Pure | The effect triggers in reverse. |
| 2     | Expel Illness        | 3  | `1`    | `Illness Ob - SI`            | Removes one [Illness](./strive-core.md#illness) of choice from a ST of choice, in hand's reach. | You contract a random [Illness](./strive-core.md#illness). | 
| 4     | Reduce Slag          | 3  | `1`    | `SI + 1`                     | Remove `SI` points of [Arcane Slag](#arcane-overheat--slag) from a ST! If successful, this spell does not cause [Arcane Slag](#arcane-overheat--slag). | Instead of removing any [Arcane Slag](#arcane-overheat--slag), you gain `+2` points of it! |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 4     | Revert Mutation      | 10 Minutes     | `6 - SI`    | 1+         | Removes `SI` [Mutations](./strive-core.md#list-of-mutations) from a ST of choice, in hand's reach. | Half (RD) of the Mutations are not removed, but randomly replaced with other ones. | You suffer a random Mutation. |

### Sanguinomancy (Arc/Tough)
In the common tongue, blood magic, utilizes fresh mage blood to disturbing effect. 

| Level | Name                 | AP | Distance        | Ob                         | Effect(s)                      | Backfire Effect(s) |
| ----- | -------------------- | -- | --------------- | -------------------------- | ------------------------------ | ------------------ |
| 0     | Infusion             | 1  |                 | `SI`                       | **Concentration (1)**: Cut a gash into your skin, arcanically charge your blood and smear it on something (like a weapon). The blood begins to boil, causing it to deal an additional `SI * 3` [Burning](./strive-core.md#damage-types) Damage. You may avoid suffering [Arcane Overheat](#arcane-overheat--slag) if you choose to suffer `1D10` Pure Damage, instead. | You suffer `SI D4` points of Pure Damage. |
| 0     | Snap                 | 2  | `10`            | Opposed by `Toughness + 1` | Snap a twig or similar thing and channel the destructive power into a victim. They suffer a [Bludgeoning Injury](./strive-core.md#bludgeoning-injuries) and `SI * 2` points of Pure Damage. | You suffer the Injury, instead. |
| 1     | Blood Whip           | 2  | `SI * 5`        | `Opposed`                  | Have your blood lash out at a ST. You may avoid suffering [Arcane Overheat](#arcane-overheat--slag) if you choose to suffer `1D10` Pure Damage, instead. <br> `≤ 1`: `5 + SI` [Slashing](./strive-core.md#damage-types) <br> `= 2`: `5 + SI * 2` [Slashing](./strive-core.md#damage-types) <br> `≥ 3`: `5 + SI * 3` [Slashing](./strive-core.md#damage-types) | You suffer `1D10` points of Pure Damage. |
| 2     | Blood Boil           | 2  | `SI * 2`        | Opposed by `Toughness + 1` | Bring a ST's blood to a boil. <br> `≤ 1`: `SI * 2` Pure <br> `= 2`: `SI * 3` Pure <br> `≥ 3`: `SI * 4` Pure | You suffer `1D10 Burning` Damage, instead. |
| 2     | Bond of Suffering    | 1  | `SI * 5`        | `SI`                       | **Concentration (2)**: Your blood forms a bond between two designated creatures, who then share all Damage and healing. You may avoid suffering [Arcane Overheat](#arcane-overheat--slag) if you choose to suffer `1D10` Pure Damage, instead. | You suffer twice as much [Direct Damage](./strive-core.md#damage--effects), until the start of your next Turn. |
| 2     | Life Leech           | 2  | `1`             | Opposed by `Toughness`     | Draw the life from a ST creature of choice. Deals `SI * 3` points of Pure Damage while healing your own [HP](./strive-core.md#health-points-hp) for the same amount. May transfer `SI` points of [Bleeding](./strive-core.md#bleeding) or [Poisoned](./strive-core.md#poisoned) from to the creature, if you so choose. | The effect triggers in reverse. |
| 3     | Blood Armor          | 1  |                 | `SI`                       | **Reaction**: Upon you or an adjacent target being successfully Attacked, have your or your ally's blood form a hardened shell that absorbs up to `SI * 3` points of Damage. | You suffer `+1` [Bleeding](./strive-core.md#bleeding)! |
| 4     | Slagletting          | 2  |                 | `SI + 1`                   | Remove `SI` points of [Arcane Slag](#arcane-overheat--slag) from yourself or a ST, but suffer `2` points of [Bleeding](./strive-core.md#damage-types) Damage for each point of [Arcane Slag](#arcane-overheat--slag) that is removed! If successful, this spell does not cause [Arcane Slag](#arcane-overheat--slag). | Instead of removing any [Arcane Slag](#arcane-overheat--slag), you gain `+2` points of it and suffer `+SI` [Bleeding](./strive-core.md#bleeding)! |

**Rituals**

| Level | Name                 | Time Increment | Ob                        | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ------------------------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 3     | Crimson Tracks       | 10 Minutes     | `SI`                      | 1+         | If you have someone's blood, use it to track them up to `SI * 150` Fields far. If successful, you get a general sense of how far away and in what direction relative to your facing they are. You also glimpse a momentary fragment of their current emotional state. | The victim is overcome with an odd premonition and becomes aware *someone* attempted to track them. | Instead of tracking the target, it instead becomes briefly aware of the Ritualists' thoughts and emotions and may figure out *who* was trying to track them. |
| 5     | Puppeteer            | 1 Hour         | Opposed by `Self-Control` | 1+         | **Concentration (4)**: Command the blood of a victim to obey you. You control their actions, like a puppeteer. Any action you make them take, costs *their* AP. They may try to resist at the beginning of their every Turn, or once every minute, with a [Self-Control](./strive-core.md#self-control-toughwit) Test at Ob equal to the number of Hits you achieved. | While in control of someone else, the head Ritualist cannot move or perceive their own body. | `5` pulsating tendrils of blood burst from your skin, which last `5` Rounds. If any of the tendrils is cut, the you suffer `3` Pure Damage, each time. |

### Soul-Binding (Arc/Tough)
Also referred to as **necromancy**, this is the art and skill of calling souls from the Plane Of The Dead and binding them, to reanimate corpses or animate an otherwise unliving body. 

In order to bind a soul, a Soul-Seal is required. This seal has to take the form of a pentagram. The medium doesn't matter, although if the seal is destroyed, the soul binding is broken. So, if a mage wants to create a lasting soul-binding, an enduring medium for the seal is advisable. A mage can only ever issue commands to a soul that they themself have bound. It is not possible to command souls bound by other mages. 

| Level | Name                 | AP | Distance      | Ob                     | Effect(s)                      | Backfire Effect(s) |
| ----- | -------------------- | -- | ------------- | ---------------------- | ------------------------------ | ------------------ |
| 0     | Soul Blast           | 2  | `SI * 5`      | Opposed by `Tough + 1` | Blast the soul from a ST's body. The experience weakens them, rendering them [Marked](strive-core.md#marked). <br> `≤ 1`: `SI * 2` Psychic <br> `= 2`: `SI * 3` Psychic <br> `≥ 3`: `SI * 4` Psychic | You are affected, instead. |
| 1     | Command Bound Soul   | 1  | `SI * 3`      | Opposed by `Wit - SI`  | Issue a single command that a bound soul **must** follow. | Instead of the intended command, it will hear some other, random order. Consult your GM! |
| 1     | Break Binding        | 3  |               | `SI of the seal`       | Break a Soul-Binding and send the soul back to the Plane Of The Dead, leaving its former body inanimate and soulless. | Your soul is momentarily displaced from your body. You suffer `10` points of Psychic Damage! |
| 2     | Soul Tether          | 1  | `SI * 5`      | `2`                    | **Concentration (3)**: An ethereal tether forms between two designated creatures, who then share all Damage and healing. Both creatures are perfectly aware of each other's location and current emotional state and may even exchange thoughts. | You suffer twice as much Damage from all physical sources, until the start of your next Turn. |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 0     | Call and Bind a Soul | 10 Minutes     | `SI`        | 1+         | Create a Soul-Binding at the strength of the chosen `SI`. The larger, heavier and more complex a body is, the harder it is to create a binding. Anything larger than, heavier or more complex than a human will make the Soul-Binding harder. `2` for a small and simple, `3` for a moderate, `4` for a large and `5+` for a huge and complex binding. Consult your GM. Requires a Soul-Seal. Replacing an existing binding is possible, but the Test must exceed the original soul-seal's strength. | The ordeal is particularly difficult and causes `+3` [Strain](./strive-core.md#stamina--strain). | Your soul is momentarily displaced from your body. You suffer `1D10` points of Psychic Damage! |
| 5     | Call back a Soul     | 1 Hour         | `5`         | 1+         | Target a specific soul and recall them into their prior body. This isn't, strictly speaking, the same as binding a soul. It is easier to recall the soul that previously inhabited a body, the shorter the time of death has been. However, targeting a specific soul is an immensely difficult undertaking and shouldn't be taken lightly. | The ordeal is particularly difficult and causes `+3` [Strain](./strive-core.md#stamina--strain). | Your soul is evicted from your body and another soul takes its place. Your Character is effectively removed from the world. |
| 5     | Create Phylactery    | 1 Hour         | `4`         | 1          | Bind a portion of your Aetherium - soul and DNA - to a chunk of Abyssalite. For as long as the Phylactery remains intact, every time you die, it will bring you back to life near it, but every revival will cost you some of your sanity and you lose `-1` Wit. | The Phylactery becomes flawed. It will revive you as planned, but imperfectly. You suffer `+1` random Injury upon revival. | Your soul is temporarily drawn into the Phylactery and your body becomes a mindless Zombie for `5` Rounds! |

### Telekinesis (Arc/Agi)
The ability to affect things and even creatures from afar, using magic instead of muscles or tools. 

When using objects as projectiles, choose the [Damage Type](./strive-core.md#damage-types) as appropriate. For example, a crossbow bolt might cause Piercing Damage, while a rock might cause Bludgeoning Damage.

The mage can only ever perform *one* movement with a spell cast. So, for example, it is not possible to violently shake things or creatures around, without casting **telekinesis** multiple times, to do so. During combat, every movement takes one Turn. Out of combat, about five seconds. A single movement is a displacement from one point to another, in a straight and uninterrupted line. 

Only targets within and up to the given *distance* can be moved and only within and up to that *distance* from the mage. 

| Level | Name                   | AP | Distance      | Ob                           | Effect(s)                      | Backfire Effect(s) |
| ----- | ---------------------- | -- | ------------- | ---------------------------- | ------------------------------ | ------------------ |
| 0     | Force Push             | 2  | `SI * 5`      | `SI`                         | In a `SI * 2` Field AoE cone, push back all, by `SI` Fields. | You lose control and the cone blasts backwards, through you! |
| 0     | Telekinesis            | 2  | `SI * 5`      | `SI`                         | Move an inanimate ST object at great velocity (if desired). Can also be used to disarm a Character, who can Oppose with Strength. It also takes an Opposed Strength roll to hold on to an object being moved while they are holding onto it. | You lose control and the object is flung in a random direction! |
| 1     | Force Wall             | 2  | `SI * 5`      | `SI`                         | Create a wall of purple force in a `SI * 2` Fields line that will push anyone who touch it back by `SI` Fields. | You lose control and the wall is formed in a random line, instead. |
| 2     | Forceful Strikes       | 1  | `SI * 5`      | `SI`                         | **Concentration (1)**: Up to `SI` MST's weapons glow purple and are enhanced with unnatural force. Every strike with them deals an additional `SI * 2` Bludgeoning Damage. | You lose control and are thrown `SI` Fields in a random direction! |
| 3     | Creature Telekinesis   | 3  | `SI * 5`      | `Opposed`                    | Force move a ST creature up to `SI * 3`. | You are thrown `SI * 2` Fields in a random direction! |
| 3     | Force Bubble           | 2  | `SI * 5`      | `Opposed`                    | **Concentration (3)**: Form a purple force bubble around a ST that will move with them. It is up to `SI` Fields in radius large and will prevent anything from entering or leaving it. The bubble will push aside all other characters and prevents any and all abilities from passing it. Attacking through it is impossible, but so is helping an ally. | The bubble becomes stationary, instead, and stays for `3` Rounds. |

**Rituals**

| Level | Name                 | Time Increment | Ob          | Ritualists | Effect(s)                      | Side-Effect(s)     | Backfire Effect(s) |
| ----- | -------------------- | -------------- | ----------- | ---------- | ------------------------------ | ------------------ | ------------------ |
| 4     | Grand Levitation     | 1 Hour         | `SI`        | 1+         | **Concentration (4)**: Everything in a `SI * 10` Field diameter begins to levitate, up to `SI * 5` Fields high above the ground. This may even include the ground, for example to create a levitating island. | Wayward force streams form, which push and pull objects in random directions, by `SI * 3` Fields. | The forces at work form an unstable torrent, `SI * 5` squares in diameter, that crushes everything it comes into contact with, for `SI * 4` Bludgeoning Damage. |

### Telepathy (Arc/Wit)
The ability to communicate wordlessly, to alter emotions and even issue compelling commands against another's will. 

**Spell-Backfire**

You are dazed and struck with confusion. Roll `1D4`: On `1`: Become [Berserk](./strive-core.md#berserk), `2`: [Jealous](./strive-core.md#jealous), `3`: [Terrified](./strive-core.md#terrified), `4`: [Stunned](./strive-core.md#stunned)

**Spell Catalogue**

A non-exhaustive catalogue of pre-defined Spells. Feel free to [invent more](#spell-construction)! 

| Level | Name                   | Phenomenon        | Action /<br> Reaction | Geometry        | Targets    | Range          | Ob                        | AP   |
| ----- | ---------------------- | ----------------- | --------------------- | --------------- | ---------- | -------------- | ------------------------- | ---- |
| 0 / 1 | Wordless Communication | Connect: Establish a psychic connection, allowing wordless communication. | Action | Touch / Point | `1` / `SI` | `1` / `SI * 2` | `Opposed - SI` / `Opposed` | `2` |
| 0 / 1 | Read Thoughts          | Intrude: Forcibly enter the mind of another, unbeknownst to them and read their immediate thoughts. | Action | Touch / Point | `1` / `SI` | `1` / `SI * 2` | `Opposed - SI` / `Opposed` | `2` |

| Level | Name                   | AP | Distance       | Ob                             | Effect(s)                      | Backfire Effect(s) |
| ----- | ---------------------- | -- | -------------- | ------------------------------ | ------------------------------ | ------------------ |
| 0     | Wordless Communication | 2  | `SI * 4`       | `SI`                           | **Concentration (1)**: Communicate wordlessly with `SI` MST. Language barriers do not apply to this form of communication. |  |
| 0     | Read Thoughts          | 2  | `SI * 4`       | Opposed by `Self-Control - SI` | Glimpse into the thoughts of ST for a short time. | The ST instead catches a glimpse into *your* thoughts. |
| 0     | Detect Minds           | 1  | `SI * 10`      | `SI`                           | Detect all minds in a `Distance` radius around you. You can detect all organic creatures with a mind, regardless of whether they are sapient or sentient. Machine creatures are excluded. <br>`SI ≤ 1`: You can only detect the general presence of the minds, but directionless.<br>`SI ≥ 2`: You can also determine where, in relation to yourself, those minds are.<br>`SI ≥ 3`: You also glimpse an immediate, surface-level thought from each of those minds. | The ST instead catches a glimpse into *your* thoughts. |
| 2     | Change a Mind          | 2  | `SI * 4`       | Opposed by `Self-Control - SI` | Alter a creature's current state of mind and emotion. | You are affected, instead. |
| 3     | Pressing Thought       | 2  | `SI * 10`      | `SI + 1`                       | **Concentration (2)**: [Hasten](./strive-core.md#hasted) up to `SI` MST of choice. | You and your targets suffer `+1` [Strain](./strive-core.md#stamina--strain). |
| 4     | Quiet Command          | 2  | `SI * 10`      | Opposed by `2 + Self-Control - SI` | **Concentration (3)**: Issue a command to another creature, which they feel **strongly** compelled to follow. At the end of their Turn, the victim may attempt to resist it at a Self-Control Test with Ob equal to your `SI`.  | `+1` [Strain](./strive-core.md#stamina--strain) to self. |

**Phenomena**

| Level | Name                 | AP | Action /<br> Reaction | Effect(s)                      |
| ----- | -------------------- | -- | --------------------- | ------------------------------ |
| 0     | Connect              | 2  | Action                | Establish a psychic connection, allowing wordless communication, thought-reading and emotional exchange, both ways. |
| 0     | Intrude              | 2  | Action                | Forcibly enter the mind of another, unbeknownst to them. Alter their state of mind and emotion, or implant a silent command. Can increase or reduce [Pacified](./strive-core.md#pacified), [Berserk](./strive-core.md#berserk), [Jealous](./strive-core.md#jealous), [Terrified](./strive-core.md#terrified) by `SI` points, or add or remove [Hasted](./strive-core.md#hasted). |

## List of Illnesses
This list supplements the list of Injuries of the [Core rules](./strive-core.md#list-of-injuries). 

| Name              | Duration          | Effect      | Treatment |
| ----------------- | ----------------- | ----------- | --------- |
| Amber Curse       | `2D10` Days     | The victim finds it difficult to feel the flow of magic through their body. `-1D4` [Arcana](#arcana-arc); `-1D4` to any magic Skills and [Rune-Using](#rune-using-agiwit). | Conventional methods cannot treat this Illness. It can be treated with a potion of powdered [Abyssalite](#abyssalite). |

## List of Character Traits
The following is a list of all [Character Traits](#character-traits) of this Module.  See also the [Core Character Traits](./strive-core.md#list-of-character-traits).

### Anti-Mage
You are entirely incapable of Magic, to the point that the Arcanosphere slows around you. Your [Arcana](#arcana-arc) Attribute can never be above Level `0`. All Magic used against you loses `1` [SI](#spell-intensity-si) **or** deals `5` points of Damage less - *you choose*.

### Armored Confidence
When wearing heavy armor, your confidence in it allows you to freely [Counter-Attack](./strive-core.md#counter-Attack) once per Round when you are Attacked.

### Breath Weapon
Obvious jokes aside, your breath can deal some tangible Damage. `1D8 + 2` of either Acid, Burning, Freezing or Poison Damage (choose one when receiving the Trait). This costs `1` AP and `1` [Stamina](./strive-core.md#stamina--strain) and launches a ranged Attack in an AoE cone with a distance of `3` Fields. Can only be used once per Round. 

### Hot-Head
When in the [Consuming Arcane Overheat](#arcane-overheat--slag) threshold, suffer `-5` points of Damage (minimum `0`) from it.

### Radiator
Whenever your Arcane Slag is reduced, it is reduced by `+1` more. Whenever your Arcane Overheat is reduced, it is reduced by `+2` more.

### Tempered
Your [Arcane Overheat](#arcane-overheat--slag) thresholds are calculated as if your Arcana was `+1` Level higher.

## Archetype Characters
This section contains some pre-defined archetypal Characters. These are mostly ready to play and serve as instructional references on how to build your own Characters. 

Their name, species, gender, age and other details are left up to you to fill out, with the help of your GM, as such details must fit their world and cannot be predicted here. Also, the initial drivers are designed to get these Characters to come together and co-operate. There is no point in playing lone wolves. You are very much expected to replace the drivers and come up with your own after the first session of play. 

### The Arcaenologist
After so many years of study and dedication to dusty tomes and repeated lectures, you realize the world cannot be found in books and scrolls - it is *out there*. Perhaps it is not yet too late to experience it all?

**Ambition**: Perhaps I could leave a lasting legacy, as well? I will craft a legendary magical artifact!

**Drivers**:
1. I wish to see all the world's wonders! 
2. I know there are many private collections full of magical marvels. I will gain access to them!
3. I have never traveled much before. I will need guidance and perhaps a group to tag along to my next destination.

**Quirks**:
1. Troublemaker: When frightened, I tend to have outbursts of my pyromanic magic. 
2. Troublemaker: I tend to drone on and ramble, testing the patience of others, especially in negotiations. 
3. Assurance: The world of magic practicioners is small enough and well connected - I know most others who engage in my craft. 

| Agi          | Awar         | Str          | Tough        | Wit          | Arc (Core)   |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| 1            | 3            | 1            | 1            | 3            | 4            |

| BI     | Sprint | Stabil | HP  | Stamina    |
| ------ | ------ | ------ | --- | ---------- |
| 7      | 1      | 0      | 20  | 2          |

**Titles of Renown**:
* Loremaster of *X* (`3`) - at the cost of `2` points that would have gone to Skills. Replace *X* with something befitting your GM's world - make sure to consult them!

**Skills**:
* **Alchemy**: Level `3`
* **History**: Level `3`
* **Magic School \<Artificing\>**: Level `4`
* **Magic School \<Pyromancy\>**: Level `3`
* **Magic School \<Restoration\>**: Level `3`
* **Reading and Writing**: Level `2`
* **Rune-Smithing**: Level `1`

**Assets**:
* 1x Scholar's noble garb
* 2x Illusionist's Powder
* 3x Dragon's Breath Potion

### The Performer
All the world's a stage! Life is a performance! And yours will be the greatest performance of all, in one way or another! You live for the stage - whether it be made of wood and curtains, or dust and blood. You seek to be excited, to excite and to support those who do either. After all, a good actor knows when to leave the stage to others...

The Performer may seem like a chaotic troublemaker, but if you pick them, don't play them like a nuisance. They're a **connoisseur of art and drama**, not some hateful *idiot*. Fan the flames only when it is *really dramatic*. And be supportive of others - they have a part in this play, too, after all!

**Ambition**: Become world renowned, in any way I might! If all life is to end, then I shall make mine **such** an end!

**Drivers**:
1. Renown doesn't come from inaction - I will fulfill a job that is sure to make me known to the world!
2. I seek thrill and excitement! And what greater thrill is there to be found, than in blood sport? I will participate!
3. Great works live on - I will invent the world's most outrageous, exciting and inspiring stage play! 

**Quirks**:
1. Troublemaker: I cannot help but fan the flames - a heated situation is always *so much more interesting*!
2. Troublemaker: I love when the blood pumps - and I seek such moments voraciously!
3. Assurance/Troublemaker: It takes one to know one - I can always recognize an actor, a charlatan and a visionary. But I *might* keep such wisdom to myself...

| Agi (Core)   | Awar         | Str          | Tough        | Wit          | Arc          |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| 4            | 3            | 3            | 2            | 1            | 0            |

| BI     | Sprint | Stabil | HP  | Stamina    |
| ------ | ------ | ------ | --- | ---------- |
| 8      | 3      | 1      | 30  | 3          |

**Traits**:
* Warcrobat - at the cost of `2` points that would have gone to Skills.

**Skills**:
* **Acrobatics,**:Level: `3`
* **Acting,**:Level: `3`
* **Entertainment,**:Level: `3`
* **History,**:Level: `1`
* **Self-Control,**:Level: `2`
* **Throwing,**:Level: `3`
* **Weapon \<Chained-Blade\>**: Level `4`

**Assets**:
* 1x Performer's garb
* 1x Chained-Blade
* 6x Throwing Blade

### The Surgeon
Everyone needs a good doctor and everyone wants to be friends with one. Whether out of altruistic instinct, or for coin, your skills with a short blade and your academic expertise will always come in useful. 

**Ambition**: Establish a hospital and make it house the world's finest medics and surgeons. My name shall live on through it!

**Drivers**:
1. I will travel the world and seek out the most renowned medics and surgeons, to convince them to join my hospital. 
2. I will find a group of foolhardy adventurers to travel with, as I will need protection and coin. And to keep honing my art. 
3. A hospital is expensive - I will convince someone influential and wealthy to fund my hospital for me. 

**Quirks**:
1. Troublemaker: If someone is in need, I will always help. Afterwards I may still ask to be paid, though.
2. Troublemaker: If someone else tries to treat Injuries, I will always push them aside and take over. Can't have the laity play doctor!
3. Troublemaker: I **do not kill** people. I *may* hurt them, though.

| Agi (Core)   | Awar         | Str          | Tough        | Wit          | Arc          |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| 4            | 1            | 2            | 2            | 4            | 0            |

| BI     | Sprint | Stabil | HP  | Stamina    |
| ------ | ------ | ------ | --- | ---------- |
| 9      | 3      | 0      | 30  | 3          |

**Skills**:
* **History**: Level: `3`
* **Medicine**: Level: `3`
* **Reading and Writing**: Level: `2`
* **Observation**: Level: `2`
* **Self-Control**: Level: `2`
* **Surgery**: Level: `4`
* **Unarmed Combat**: Level: `2`
* **Weapon \<Dagger\>**: Level: `3`

**Assets**:
* 1x Dagger
* 1x Surgeon's apron above fine white clothes
* 5x Medical Supplies

### The Tired Monster Hunter
The many years of crawling through mud, delving into filth-filled sewers, getting lost in treacherous caverns and ambushed in haunted forests have left their marks on you. Countless scars each have a story to tell, but you are far too tired to recount them all. You would love nothing more than to settle down and retire, but you also realize the world needs you to keep up the good work, for there are still many monsters more, but not enough of *your* kind to oppose them. 

**Ambition**: Learn a simple craft and ultimately retire. But only after making sure there are enough others to follow in your foot-steps. 

**Drivers**:
1. The world is perilous and in need of heroes. I will ensure many others will successfully take up my profession. 
2. My current quarry is a particular threat. I will find allies to help me track and ultimately take it down. 
3. Others view me with unjust suspicion. I will earn the trust of a community I wish to settle down in!

**Quirks**:
1. Troublemaker: I must help others in need - life is tough enough as it is. But I refuse coin for good deeds. 
2. Assurance: I have a reputation. Others know my work and will gladly point me towards more, even offer supplies and financial aid, albeit no helping hand. 
3. Troublemaker/Assurance: Whenever I am unsure of my path, I take out my - supposedly broken - compass. Its needle always points where I am needed. I think. 

| Agi          | Awar (Core)  | Str          | Tough        | Wit          | Arc          |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| 2            | 4            | 1            | 3            | 3            | 0            |

| BI     | Sprint | Stabil | HP  | Stamina    |
| ------ | ------ | ------ | --- | ---------- |
| 9      | 3      | 0      | 40  | 4          |

**Titles of Renown**:
* Monster Hunter - at the cost of `2` points that would have gone to Skills. Consult your GM to determine which three kinds of beasts you have slain before. 

**Skills**:
* **Creature-Lore**: Level `3` - Consult your GM to determine the category of creature. 
* **Nature**: Level `3`
* **Observation**: Level `3`
* **Path-Finding**: Level `3`
* **Stealth**: Level `2`
* **Trapping**: Level `3`
* **Weapon \<Crossbow\>**: Level `4`

**Assets**:
* 1x Light Armor
* 1x Crossbow
* 2x Blackpowder Bomb

### The Warboss
Times may have been tough for you, but you'll come back from your setbacks. Thanks to your wit and skill, you always do. That usurper who took over your mercenary company won't even know what hit him once you get to him! Those many long years with your company have been the best of your life. The bonds forged in war and feasts *should* have been unbreakable. But perhaps, such bonds could be forged anew?

**Ambition**: That usurper may have my mercenary company for now, but I will take it back!

**Drivers**:
1. I need capable allies to aid my quest for revenge. I hear adventurers are always ready to work for coin, as am I. I will make friends with some of them. 
2. My allies are spent and stolen. I will earn a favor from someone influential and wealthy, to call upon later. 
3. My old company has made themselves scarce. I know they fear me. I will find out where they currently are and what their plans are.

**Quirks**:
1. Troublemaker: Whenever I get the chance, I will boast wholeheartedly of my exploits and those of my company! Who cares if not everything we did was *legal*?
2. Assurance: Many negotiations in the past have taught me valuable appraisal skills. I can always tell if *something seems off* in an offered deal. 
3. Troublemaker/Assurance: You never know where the enemy lurks. I always have a weapon and my armor ready. 

| Agi          | Awar         | Str          | Tough        | Wit (Core)   | Arc          |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| 2            | 1            | 2            | 4            | 4            | 0            |

| BI     | Sprint | Stabil | HP  | Stamina    |
| ------ | ------ | ------ | --- | ---------- |
| 7      | 3      | 0      | 50  | 5          |

**Skills**:
* **Commanding**: Level: `3`
* **Medicine**: Level: `2`
* **Mercantilism**: Level: `2`
* **Path-Finding**: Level: `2`
* **Self-Control**: Level: `2`
* **Shield**: Level: `3`
* **Warfare**: Level: `4`
* **Weapon \<Light Blade\>**: Level: `3`

**Assets**:
* 1x Light Blade
* 1x Shield
* 1x Medium Armor

# Game-Mastery
This and the following sections are reserved solely for the GM's eyes. Reading on as a player may spoil many surprises and the fun of discovery for you. 

# NPC Builder
Fantasy-themed additions to your options in the Core [NPC Builder](./strive-core.md#npc-builder). 

## Legendary Actions
You may choose any number from the following Fantasy-themed [Legendary Actions](#legendary-actions) to bolster a NPC's capabilities. Keep the number as low as possible, to prevent a creature too powerful or tedious to beat and less tiresome for you to manage. 

### The Ritual Must Complete! (-4 Points; +4 CR)
Up to `2` times a day, when your current [Ritual](#rituals) *would* be interrupted, it instead continues and can no longer be interrupted until the end of the Round. 

# Your World
This section complements the one from the [Core Rules](./strive-core.md#your-world). 

## Fantasy Player Species
One of the major draws to a medieval fantasy world, is its potential for diversity and variety. The following is an offering of various playable Fantasy-themed species for you to incorporate, adapt or be inspired by as you please. They are designed to be distinct, and markedly different from one another. Each has unique strengths and weaknesses - they are **not** just *re-colored humans*. 

Note that each of these is only a **game mechanical suggestion**. No assumptions about possible cultural backgrounds is made. The GM has the final say as to which of these species actually exists in their world, what their cultures are, and what mechanical differences they might offer. As a GM, see the entries below as templates, or inspiration for your own world. 

### Human
While not the most interesting option available, it is by no means boring to play a human, who are highly adaptable and stubborn creatures. During [Character Creation](./strive-core.md#character-creation), you may [pick **two** Traits](./strive-core.md#determine-character-traits), instead of just one.

Innate Traits:
* **Stubborn**: `+1` [Edge](./strive-core.md#edge) for any Test against the elements. Humans struggle defiantly against the cold and heat, against storms and through harsh treks.
* **Resilient**: `+1` [Edge](./strive-core.md#edge) for any Test against Illnesses and Injuries!
* **Bounce Back**: Recover `5` more HP and `+1` Stamina and reduce Strain by one more point, every [Recovery](./strive-core.md#recovery). And recover an additional +4 HP for every Hit when healed. 

### Bird-Folk
Semi-anthropomorphic avians, whose ability to fly short distances makes them valued scouts and messengers. 

Innate Traits:
* **Glider**: Can fly up to `15` Fields, at a time. 
* **Imitator**: Can imitate voices or sounds previously heard. Requires an [Acting](./strive-core.md#acting-awarwit) Test at Ob `2`, for which you gain `+1` [Edge](./strive-core.md#edge). 
* **Hollow Bones**: Every Level in Toughness only grants you only `+7` maximum HP, instead of `+10`.

### Cat-Folk
Anthropomorphic felines, that come in one of two variants. Generally, they're as tall as humans, walk like them and talk like them. 

Innate Traits:
* **Night-Eye**: Can see fairly well in dim light circumstances. Where others might receive a higher Ob to Awareness based Tests in low-light conditions, you suffer no such penalty! 
* **Magic-Sensitive**: Can sense magic on touch. 

#### Tiger-Cat-Folk
Larger, broader and stronger, with the name-giving tiger stripe fur pattern, these Cat-Folk are less intelligent, but more imposing and arrogant. They lack grace, but not courage. 

Innate Traits:
* **Brawn Over Brain**: `-2D` to all Tests that require Wit, but `+1` [Edge](./strive-core.md#edge) to all Tests that require Strength.

#### Lean Cat-Folk
This variant is lean, known for its deftness and acrobatic skill. They move gracefully and precisely. 

Innate Traits:
* **Cat's Agility**: `-2D` to all Tests that require Strength, but `+1` [Edge](./strive-core.md#edge) to all Tests that require Agility.

### Rodent-Folk
Anthropomorphic Rodents, who are even more diverse than humans, and yet also more narrowly specialized. Generally, they're much shorter and more squat than humans. 

Innate Traits:
* **Frail**: Every Level in Toughness only grants you only `+7` maximum HP, instead of `+10`.
* **Cheek-Pouches**: You may store up to `2` bulk `1` Assets in your very stretchy cheeks, in your mouth, separately from your other Luggage. Producing Assets from or storing them in your mouth is free and costs no AP.

#### Urban Rodent-Folk
Uniquely adapted to condensed living areas, these Rodent-Folk know how to utilize what little free space they have available. 

Innate Traits:
* **Efficient Packer**: Living in the city often means cramped living quarters for your kind. You've learned to make the most of what little space you have, stacking and packing efficiently, allowing you to cram about `50%` more Bulk into storage containers and vehicles and to increase stack sizes in your Luggage by the same amount!
* **Doctor's Nose**: The risk of disease in densely populated cities has trained your nose. You can effectively smell all disease in a `5` Field radius around you. 

#### Desert Rodent-Folk
Adapted to vast hills of scorching sands, these Rodent-Folk don't so much run, as hop and skip across the sand. They're even leaner and smaller than other Rodent-Folk. 

Innate Traits:
* **Jumping Legs**: You have legs built for powerful hops - to minimize contact with the ground below, allowing you to move and jump and additional `+2` Fields per AP spent!
* **Lightweight**: Being particularly light, it is easier to pick you up and potentially even to throw you. You count as a bulk `3` object when thrown.

#### Jungle Rodent-Folk
Living in dense jungles, teeming with dangerous flora and fauna, the safest place is often found high above ground. That is where the Jungle Rodent-Folk thrive. 

Innate Traits:
* **Prehensile Tail**: Your tail is prehensile and strong, effectively granting you a third hand - lacking a thumb, obviously - with which to hold Assets, up to Bulk `2`. Your tail also helps you climb and perform acrobatic feats, granting you `+1` [Edge](./strive-core.md#edge) on [Acrobatics](./strive-core.md#acrobatics-agistr) Tests!

### Wolf-Folk
Anthropomorphic Wolves, larger and broader than humans, with an imposing stature. They walk on two legs, but with a slight hunch, they look more like beast, than man. This further reinforces their intimidating nature. 

Innate Traits:
* **Acute Nose**: Can identify any type of creature whose smell it knows, by its odor. This works even in very "smelly" environments. You can use this ability to track just about anyone or anything, provided you have something that uniquely identifies them.
* **Bestial Frame**: `+1` [Edge](./strive-core.md#edge) on [Persuasion](./strive-core.md#persuasion-witwit) Tests when intimidating. 
* **Simple and Focused**: `-2D` to all Tests requiring Wit, but `+1` [Edge](./strive-core.md#edge) on Tests requiring Awareness. 

# Creature Compendium
A by no means exhaustive list of medieval-fantasy themed creatures for the GM to draw from. 

In the Characteristics blocks below, when armor is concerned, it may be noted in the form `U/F/S`, which are simply the pre-calculated values the armor provides under consideration of the degrees of [Flanking](./strive-core.md#flanking). The order is always: Unthreatened, Flanked and Surrounded. However, armor may also be noted as a plain value, e. g. `5`, which implies the creature does not suffer [Flanking](./strive-core.md#flanking) and enjoys a flat resistance. Inversely, a negative number implies a particular weakness. E.g. `-5 Freezing` implies a creatures always takes an additional `5` points of Freezing Damage whenever it suffers any amount of Freezing Damage, **before** armor and resistances are applied. 

## Abyssal
Home to the most nightmarish monsters is the abyss, deep underground - a microcosm of horrors at war. 

### Foggart
The Foggart is a peculiar creature that hides in a miasma of its own making. 

* **Power**: Regular, CR: `8`
* **Roles**: 
  * Artillery, Trapper
* **Behavior**:
  * Will always try to create a miasma to then hide in. 
  * Will Spew Poison from within the miasma. 
* **Tags**: Abyssal

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 3   | 5    | 3   | 3     | 2   | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 9  | 3      | 0      | 30 | 9       | 2D  | Poison 8 |

**Traits**:
* Obscured Malice: While obscured by your miasma, you become [Invisible](./strive-core.md#invisible) and gain `+1` Edge on all Tests.

**Assets**: None

**Skills**:
* **Spray Miasma (Awar/Tough)**:
  * Level: `5`, AP: `2`, AoE `5` radius, Innate
  * **Concentration**: Spray a miasma of faintly sparkling dark, faintly green fog that covers an area of up to `10` Fields in diameter, immediately around you. It is impossible to see through and all Actions within or through it relying on sight suffer a `+2` Ob Penalty. 
  * Any other creature caught in the miasma starts coughing uncontrollably, loses `1` AP upon entering the cloud and regains `1` AP less every Turn. 
  * The fog burns well! If set aflame, the entire miasma cloud turns into a fire cloud, that causes `4` Burning Damage every Tick.
* **Spew Poison (Awar/Tough)**:
  * Level: `5`, AP: `2`, AoE `5` cone, Innate
  * Spew poison at up to `3` targets. 
  * `≤ 1`: `2` Poison
  * `= 2`: `4` Poison
  * `≥ 3`: `8` Poison

### Mycoslug
The Mycoslug is a massive slug, its body overgrown with pink-hued fungus. It moves sluggishly and leaves behind a foul-smelling trail. Its mere presence fills the surrounding air with noxious fumes that irritate the lungs and may cause serious illness.

* **Power**: Regular, CR: `3`
* **Roles**: Trapper, Tank
  * Its presence alone makes an area dangerous to inhabit.
  * When threatened, it releases poisonous spores to further contaminate its surroundings.
  * It is slow and unarmored, but its considerable bulk and Toughness make it difficult to eliminate quickly.
* **Behavior**:
  * Mycoslugs are generally passive, slowly traversing their habitats while spreading fungal growth.
  * They rarely pursue fleeing creatures, preferring to remain in their territory.
  * When threatened, they shake their bodies violently, releasing clouds of poisonous spores.
* **Tags**: Abyssal, myconid, mollusc

| Agi | Awar | Str | Tough | Wit  | Arc |
| --- | ---- | --- | ----- | ---- | --- |
| 1   | 2    | 3   | 5     | 1    | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 4  | 3      | 2      | 50 | 10      | 1D  |       |

**Traits**:
* [Sluggish](./strive-core.md#sluggish-4-points-2-cr): The creature starts its Turn with only `+2` AP, instead of the default.
* **Foul Presence**:
  * A constant cloud of foul fumes surrounds the Mycoslug in an AoE `3` radius. Other creatures within this area suffer `-1` AP regain per Turn due to uncontrollable coughing. Whenever a creature enters this area, it must succeed a Toughness Test at Ob `2`, or contract a random Illness. A creature can only ever suffer one Illness from this source.

**Assets**: None

**Skills**:
* **Poisonous Spores (Tough/Tough)**:
  * The Mycoslug violently shakes its body, releasing poisonous spores into its surrounding fumes. The spores contaminate its entire AoE `3` radius until the start of its next Turn. Other creatures inside the area when the spores are released, or that enter it while the spores remain, must succeed a Toughness Test at Ob `2`, or suffer `1` point of [Poisoned](./strive-core.md#poisoned). The Mycoslug is unaffected by its own spores.
  * Level: `1`, AP: `1`, Innate

## Aquatic
Creatures to be found at sea or in deep lakes. 

### Bog-Monster
A Bog-Monster is a hulking aquatic predator whose body loosely resembles that of an enormous octopus. Several massive tentacles extend from its central body, each lined with fleshy suckers and tipped with a crown of dangerous spikes. At its center lies a gaping maw, lined with countless sharp teeth, eagerly awaiting whatever its tentacles deliver. The maw is flanked by two large, motionless eyes that stare aimlessly into the void. Its skin is rough and dark green, covered in irregular black speckles, and often coated in mud and algae.

Bog-Monsters are ambush predators, spending most of their time submerged in murky waters. They are surprisingly patient hunters, waiting for unsuspecting prey to approach before ensnaring several victims at once.

* **Power**: Elite, CR: `15`
* **Roles**: Disruptor, Artillery, Tank
  * A formidable opponent capable of controlling several victims simultaneously. Its tentacles prevent enemies from freely repositioning, while its poisonous attacks punish those who keep their distance or gather too closely.
  * Particularly dangerous in confined spaces or environments where water limits the victims' mobility.
* **Behavior**:
  * Lies partially submerged in muddy or stagnant water, often with only its eyes and upper tentacles visible.
  * Prefers to ambush prey rather than actively pursue it.
  * Attempts to ensnare several opponents with its tentacles before releasing its poisonous cloud.
  * Uses its poisonous spines against distant opponents or those who manage to escape its grasp.
  * Will retreat into deeper water when severely wounded.
* **Tags**: Aquatic, cephalopod, mollusc

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 4   | 4    | 8   | 8     | 1   | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 9  | 6      | 4      | 80 | 16      | 2D  | Poison 8 |

**Traits**:
* [Swimmer + Aquatic](./strive-core.md#swimmer--1-point-1-cr)

**Assets**: None

**Skills**:
* **Many-Armed Grasp (Agi/Str)**:
  * Sweep up to `3` targets within reach with your enormous tentacles. Each target caught is [Grappled](./strive-core.md#grappled) by you.
  * Level: `5`, AP: `2`, Ob: `Opposed`, Ranged: `5`, Innate
  * `≤ 1`: `2` Piercing; targets are Grappled.
  * `= 2`: `5` Piercing; targets are Grappled.
  * `≥ 3`: `8` Piercing; targets are Grappled.
* **Pull (Str/Str)**:
  * Pull all targets you're currently Grappling towards your gaping maw. 
  * Level: `6`, AP: `1`, Ob: `1`, Innate
  * `≤ 1`: Pull `2`.
  * `= 2`: Pull `3`.
  * `≥ 3`: Pull `5`.
* **Bite (Str/Str)**:
  * Bite an adjacent ST creature with your teeth-lined maw. 
  * Level: `6`, AP: `1`, Ob: `1`, Innate
  * `≤ 1`: `5` Piercing + `2` Poison
  * `= 2`: `8` Piercing + `3` Poison
  * `≥ 3`: `12` Piercing + `4` Poison
* **Toxic Cloud (Tough/Str)**:
  * Expel a cloud of poisonous gas from your maw, filling the surrounding area. All targets caught within the cloud suffer Poison Damage.
  * Level: `5`, AP: `3`, Ob: `1`, AoE `4` radius, Innate
  * `≤ 1`: `5` Poison
  * `= 2`: `7` Poison
  * `≥ 3`: `9` Poison; `+1` [Poisoned](./strive-core.md#poisoned)
* **Venom Spines (Agi/Awar)**:
  * Spit a poisonous spine at a target, up to `10` Fields away. The spine is barbed and carries a potent toxin.
  * Level: `4`, AP: `1`, Ob: `Opposed`, Ranged: `10`, ST, Innate
  * `≤ 1`: `3` Piercing + `2` Poison
  * `= 2`: `5` Piercing + `3` Poison
  * `≥ 3`: `8` Piercing + `4` Poison

### Fishman
A stunted, bipedal fish-creature with a large maw lined with countless crooked shark-teeth. 

* **Power**: Regular, CR: `4`
* **Roles**: Brawler, Disruptor
  * Fairly versatile, and can engage foes in melee and at range. 
* **Behavior**: 
  * Travels the sea in small groups, looking for easy prey and the occasional trading vessel to board and pillage. 
  * Low morale - will not fight to the death and will flee if the fight goes poorly. 
* **Tags**: Aquatic, fish

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 4     | 3     | 3     | 3     | 2     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 3      | 0      | 30  | 6          | 3D     |                   |

**Traits**:
* [Swimmer + Aquatic](./strive-core.md#swimmer--1-point-1-cr)

**Assets**: None

**Skills**:
* **Fresh Catch (Agi/Awar)**:
  * Throw a net to impede your foes' movement.
  * Level: `4`, AP: `2`, Ob: `2`, Ranged: `10`, AoE `2` Cube, Prefer Range, Innate
  * `≤ 1`: Up to `1` target Rooted.
  * `= 2`: Up to `2` targets Rooted.
  * `≥ 3`: Up to `3` targets Rooted.
  * It takes anyone captured by the net `3` AP to break free. It costs `2` AP to free *another* Character from the net. Anyone caught in the net **cannot help** their ally get free. 
* **Slash (Agi/Str)**:
  * Slash a sharp coral sword at a ST. 
  * Level: `4`, AP: `2`, Ob: Opposed, Melee, ST, Innate
  * `≤ 1`: `5` Slashing
  * `= 2`: `7` Slashing
  * `≥ 3`: `9` Slashing
* **Throw Harpoon (Agi/Awar)**:
  * Throw a net to impede your foes' movement.
  * Level: `3`, AP: `2`, Ob: Opposed, Ranged: `6`, Prefer Range, Innate
  * `≤ 1`: `4` Piercing
  * `= 2`: `5` Piercing
  * `≥ 3`: `7` Piercing

### Fishman Champion
A broad, bipedal fish-creature with a large maw lined with countless crooked shark-teeth. This variant is much taller and more muscular, with two pairs of finned arms. It holds a trident in one of its hands, around which arcs of electricity jump to its hands. 

* **Power**: Elite, CR: `10`
* **Roles**: Brawler, Commander
  * Fairly versatile, and can engage foes in melee and at range. 
* **Behavior**: 
  * Often the leader of a Fishman raiding party. 
* **Tags**: Aquatic, fish

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 4     | 3     | 4     | 4     | 3     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 10     | 4      | 2      | 40  | 8          | 3D     |                   |

**Traits**:
* [Swimmer + Aquatic](./strive-core.md#swimmer--1-point-1-cr)
* Tough Scaly Skin:
  * Prot: `10/5/0` Slashing
  * Prot: `6/3/0` Piercing
  * Prot: `3/1/0` Bludgeoning

**Assets**: None

**Skills**:
* **Trident Thrust (Agi/Str)**:
  * Stab a ST with your trident. 
  * Level: `4`, AP: `2`, Ob: `2`, Melee, AoE, Innate
  * `≤ 1`: `6` Slashing
  * `= 2`: `8` Slashing
  * `≥ 3`: `12` Slashing
* **Throw Lightning (Agi/Arc)**:
  * Throw a bolt of lightning at a ST.
  * Level: `3`, AP: `2`, Ob: Opposed, Ranged: `10`, Innate
  * `≤ 1`: `7` Electrical
  * `= 2`: `10` Electrical
  * `≥ 3`: `14` Electrical
  * `+1` Arcane Slag to self.
* **Zap Into Action (Arc/Arc)**:
  * Once per Round, zap an ally, electrifying them for `3` Electrical Damage and granting them an immediate Turn with `3` AP!
  * Level: `4`, AP: `1`, Ob: `1`, Ranged: `10`, Innate
  * `+1` Arcane Slag to self.

### Flying Carpet
This creature earns its peculiar name by its huge, flat body, shooting out of the water to pick sailors off ships. These predatorial monsters are covered in a dark, tar-like substance and their undersides are lined with hundreds of hook like legs. A flying carpet is a terror of many a sailor and has ended enough to birth legends and myths surrounding their kind. 

While they prefer the water, they can also be found on land, where they'll keep most of their body off the ground at most times, further reinforcing their name. 

Anything they catch on their hooks eventually gets absorbed into their underside, where it is digested.

* **Power**: Legendary, CR: `20`
* **Roles**: Ambusher, Tank
  * Best employed as a narrative challenge, rather than a Combat challenge. This thing is quite capable of repeatedly smashing into ships with its massive body, causing considerable damage. 
  * If you really need it in a Combat challenge, have its attacks grow fiercer over time, so the PCs have time to adjust to this foe. Keep in mind that it will take bigger ordnance to actually injure it. 
* **Behavior**: 
  * Mostly hunts by sweeping its massive body through schools of fish, hoping to catch some. 
  * Mostly ambushes ships at night, trying to pick off sailors or to straight up break the ship down, to then hunt the drifting sailors in the water. 
* **Tags**: Aquatic, mollusc

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 4     | 3     | 7     | 8     | 2     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 6      | 5      | 80  | 16         | 0      |                   |

**Traits**:
* [Swimmer + Aquatic](./strive-core.md#swimmer--1-point-1-cr)
* Tough Skin:
  * Prot: `15` Slashing
  * Prot: `15` Piercing
  * Prot: `10` Bludgeoning

**Assets**: None

**Skills**:
* **Body Slam (Agi/Tough)**:
  * Slam your massive body down, crushing anything beneath in a straight `20` AoE Line. 
  * Level: `5`, AP: `2`, Ob: `1`, Melee, AoE Line, Innate
  * `≤ 1`: `8` Bludgeoning
  * `= 2`: `12` Bludgeoning
  * `≥ 3`: `20` Bludgeoning
* **Fly (Agi/Str)**:
  * Shoot out of the water and rake your myriad hooks across the target's surface, affecting everything in a `20` AoE Line. 
  * Level: `5`, AP: `3`, Ob: `1`, Melee, AoE Line, Innate
  * `≤ 1`: `6` Slashing
  * `= 2`: `10` Slashing
  * `≥ 3`: `16` Slashing

## Cursed
Beings that suffer some terrible curse, both reversible and irreversible. 

### Werewolf
Whether through the bite, or blood, a Werewolf's curse transforms its victim into a horribly twisted fusion of man and beast - a fierce predator driven by insatiable hunger. 

* **Power**: Legendary, CR: `20`
* **Roles**: Ambusher, Brawler, Shock-Trooper
  * An extremely dificult to hit, mobile brawler that benefits from moon lit battlefields. 
* **Behavior**: 
  * Constantly stalks the land in search of prey. 
* **Tags**: Canine

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 6     | 4     | 6     | 3     | 3     | 3     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 13     | 4      | 0      | 30  | 6          | 5D     |                   |

**Traits**:
* [Fast](./strive-core.md#fast--2-points-2-cr)
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Hyperactive + Multi-Initiative](./strive-core.md#hyperactive--1-points-1-cr)
* [Gritty](./strive-core.md#gritty--5-points-6-cr)
* [Moon Affinity](./strive-core.md#moon-affinity--7-points-4-cr);

**Assets**: None

**Skills**:
* **Acrobatics**: Level `5`
* **Bite (Agi/Str)**:
  * Bite down hard at a ST with strong and sharp teeth. 
  * Level: `4`, AP: `2`, Ob: Opposed, Melee, ST, Innate
  * `≤ 1`: `5` Piercing
  * `= 2`: `8` Piercing
  * `≥ 3`: `12` Piercing
* **Rend (Agi/Str)**:
  * Strike at a ST with sharp claws. 
  * Level: `5`, AP: `2`, Ob: Opposed, Melee, ST, Innate
  * `≤ 1`: `6` Slashing
  * `= 2`: `9` Slashing; `+1` [Bleeding](./strive-core.md#bleeding)
  * `≥ 3`: `12` Slashing; `+2` [Bleeding](./strive-core.md#bleeding)

## Corruptions
Wherever powerful magic is cast, the Arcanosphere is disturbed, its winds accelerated unnaturally. If the torrents become too great, they begin warping reality unpredictably. Things caught in the storm become affected. If exposure is too long, they morph and transform into Corruption monsters - nightmarish things that don't follow the rules of this reality. While some of these abominations may be relatively feeble, others would challenge armies. 

### Hunched Dread
Warped bones are held together by sinew and parched remnants of skin. The heavily hunched creature moves with uncanny precision, although the tangle of malformed extremities forbid any elegance. The skull is laid bare, tentacle-esque boney protrusions dangle and deviously curl from it. Although it lacks eyes, its gaze is straight and filled with dark intent. 

* **Power**: Elite, CR: `10`
* **Roles**: Ambusher, Disruptor
  * A tricky and annoying foe, that will kidnap victims and drag them off to dark places, where it cages them, left to rot. 
* **Behavior**: 
  * Stalking the darkness, or waiting patiently for victims to draw near. 
  * Will attempt to drag off a single victim and then erect a Twisted Cage around them. 
  * If surrounded by foes, tries to Twisted Cage as many of them as possible, before attempting a daring escape. 
  * Prefers to stay on the move. Doesn't stand around idly when in combat. 
* **Tags**: Corrupted

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 6     | 3     | 6     | 3     | 3     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 12     | 6      | 0      | 30  | 6          | 3D     |                   |

**Traits**:
* [Fast](./strive-core.md#fast--2-points-2-cr)
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Climber + Sticky](./strive-core.md#climber--2-points-2-cr)

**Assets**: None

**Skills**:
* **Kidnap (Agi/Str)**:
  * Envelop a ST and drag them off. The victim counts as [Grappled](./strive-core.md#grappled). 
  * Level: `5`, AP: `2`, Ob: Opposed, Melee, ST, Innate
* **Twisted Cage (Arc/Arc)**:
  * Form a cage of twisted earth and bone around a ST, up to `10` Fields away, who is considered [Rooted](./strive-core.md#rooted) and due to the constricted space, suffers `+1` Ob to all Tests.
  * Level: `5`, AP: `2`, Ranged, ST, Innate

### Huskfallen
Muscle and bone are laid bare and mutated, as the monster's skin is akin to a tree's bark. It is heavily hunched over and low to the ground. Its double-jointed arms jut out above the shoulders and at the ends of its overgrown hands bony claws curve outward like daggers. 

* **Power**: Feeble, CR: `6`
* **Roles**: Tank
  * On its own, barely a challenge. Employ it with more of its kind as a mobile meat shield for higher value targets. 
  * Will also grapple enemies, keeping them in place and an easier target for its larger allies. 
* **Behavior**: 
  * Often accompanies greater Corruption monsters, like an escort. 
* **Tags**: Corrupted

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 2     | 3     | 3     | 2     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 6      | 3      | 0      | 30  | 6          | 1      |                   |

**Traits**: None

**Assets**: None

**Skills**:
* **Rend (Agi/Str)**:
  * Tear a ST to shreds with your claws. 
  * Level: `3`, AP: `2`, Ob: Opposed, Melee, ST, Innate
  * `≤ 1`: `3` Slashing
  * `= 2`: `4` Slashing
  * `≥ 3`: `5` Slashing
* **Grapple (Agi/Str)**:
  * Grapple a ST. Gain `+1` Edge for Grapple Tests.
  * Level: `3`, AP: `2`, Ob: Opposed, Melee, ST, Innate

### Tentacled Tarbeast
A massive, bipedal abomination. Its thin limbs are too long for its proportions, feet and hands larger than they should be and always with at least a slight bend, like the creature simply cannot straighten itself. Nasty crooked claws tip the ends of its elongated fingers. The upper body is one amorphous shape, housing multiple eyes randomly breaking through the skin. Multiple tentacles curve from its hunched back, writhing like seaweed. Its skin is a matte purple and amorphous, like the ripples in the surface of a lake, always moving.

* **Power**: Legendary, CR: `20`
* **Roles**: Shock-Trooper, Tank
  * A considerable challenge and a dangerous foe, that will Spew Taint to create more of its wicked kind. 
* **Behavior**: 
  * Roams the more heavily corrupted regions of the world, where the Arcanosphere's torrents are rampant. 
* **Tags**: Corrupted

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 5     | 3     | 6     | 10    | 2     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 10     | 7      | 3      | 100 | 20         | 3D     |                   |

**Traits**:
* [The Flesh is Malleable](#the-flesh-is-malleable)
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Hyperactive + Multi-Initiative](./strive-core.md#hyperactive--1-points-1-cr)

**Assets**: None

**Skills**:
* **Rend (Str/Tough)**:
  * Tear a ST to shreds with your claws. Cannot be used against a target you're currently Grappling. 
  * Level: `5`, AP: `2`, Ob: Opposed, Melee, ST, Innate
  * `≤ 1`: `8` Slashing
  * `= 2`: `10` Slashing; `+1` [Bleeding](./strive-core.md#bleeding)
  * `≥ 3`: `13` Slashing; `+1` [Bleeding](./strive-core.md#bleeding)
* **Spew Taint (Arc/Arc)**:
  * Spew the Taint at a victim, up to `5` Fields away, causing `+2` [Corruption](#corruption) in the victim.
  * Level: `4`, AP: `2`, Ob: Opposed, Ranged, ST, Innate
* **Tentacles (Agi/Str)**:
  * **Crushing Squeeze**:
    * Once per Turn, squeeze the life out of a currently Grappled ST victim, causing `10` Bludgeoning Damage. 
    * Level: `4`, AP: ` 1`, ST, Innate
  * **Grapple**:
    * Grapple a ST with your tentacles, up to `3` Fields away. 
    * Level: `4`, AP: ` 1`, Opposed, ST, Innate

#### The Flesh is Malleable
Upon the start of your turn, regain `6` HP and remove one Injury!

**Legendary Actions**:
* **Transform The Flesh**:
  * Once per Round, remove all currently active Conditions and heal `2` HP for each. 
* **Split**:
  * Once a day, upon reaching half HP, split and duplicate yourself. Each half now has `50` current and maximum HP, but also half Toughness and `4` Strength. 

### Threaded Puppeteer
Stilted legs hold aloft a large body comprised of tendrils pulsating with light. Its abstract form is vaguely humanoid, though it lacks any natural features. The air around it crackles with energy. 

* **Power**: Elite, CR: `10`
* **Roles**: Disruptor
  * A considerable challenge that turns foes against their former allies. May prove deadly to singular enemies who have no allies to bust them out of trouble. 
* **Behavior**: 
  * Roams the more heavily corrupted regions of the world, where the Arcanosphere's torrents are rampant. 
* **Tags**: Corrupted

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 4     | 2     | 1     | 2     | 3     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 3      | 0      | 20  | 20         | 2D     |                   |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)

**Assets**: None

**Skills**:
* **Puppeteer (Agi/Arc)**:
  * Jam your flesh tendrils in a victim's skin, taking control of them, up to `5` Fields away, with `+1` Edge for the Test. If successful, the victim is under your direct control and cannot move on their own, although they may still think and speak of their own volition. The victim may attempt to break free from your control at the end of your Turn, with a successful Self-Control Test, at Ob `4`. An ally may attempt to sever the tendrils or pull loose their ally, with a Test at Ob `3`. 
  * For as long as a victim is Puppeteered, it will suffer all Damage directed towards the Threaded Terror, who suffers no Damage. 
  * Level: `5`, AP: `2`, Ob: Opposed, Ranged, ST, Innate
* **Zap (Agi/Arc)**:
  * Send a bolt of lightning from your tendrils to a ST victim, up to `5` Fields away.
  * Level: `5`, AP: `2`, Ob: Opposed, Ranged, ST, Innate
  * `≤ 1`: `6` Electrical
  * `= 2`: `8` Electrical
  * `≥ 3`: `10` Electrical

### Time-Eater
A massive, monstrous mass of bare flesh and bone. Its skin is like fish's mail, made of screaming eyeless faces, forever contorted in horror. Reality warps oddly around it, like around a black hole, but with it remaining clearly visible at the center. 

* **Power**: Legendary, CR: `30`
* **Roles**: Disruptor, Multiplier, Tank
  * A legendary foe that warps reality around it, displacing foes and creating more of its kind. 
  * This thing could easily rival the greatest of Demons without breaking a sweat. It cannot sweat. 
* **Behavior**: 
  * Roams the most heavily corrupted regions of the world, where the Arcanosphere's torrents are cataclysmic. 
  * Uses "Corrupt Reality" when enemies come within `5` Fields of it. 
  * Uses "I Remember..." whenever possible, but no more than twice in a Turn. 
* **Tags**: Corrupted

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 2     | 10    | 20    | 4     | 7     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 7      | 0      | 0      | 200 | 40         | 2D     |                   |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Shambler](./strive-core.md#shambler-2-points--2-cr)

**Assets**: None

**Skills**:
* **I Remember... (Arc/Arc)**:
  * Level: `6`, AP: `2`, ST, Innate
  * Roll `1D6`, on `1`: We Were More, `2`: You Were Not There, `3`: You Were Weaker, `4`: A Cage, `5`: You Were Slower, `6`: Being Alive
  * **We Were More**:
    * `1D4`, Spawn up to... 1: `5` [Huskfallen](#huskfallen), 2: `3` [Hunched Dread](#hunched-dread), 3: `2` [Threaded Terror](#threaded-puppeteer), 4: `1` [Tentacled Tarbeast](#tentacled-tarbeast)
    * Only fills up the numbers of allies, but does not exceed them. For example, through this Ability, no more than `5` Huskfallen can exist at a time. 
  * **You Were Not There**:
    * Displace up to `3` foes randomly (see [Random Direction](./strive-core.md#random-direction)), up to `6` Fields far.
  * **You Were Weaker**:
    * Inflict `+1` [Bleeding](./strive-core.md#bleeding) to `3` foes. 
  * **A Cage**:
    * Cages of bone form around `3` foes, [Rooting](./strive-core.md#rooted) them. Each cage has `10` HP and lasts `3` Rounds. 
  * **You Were Slower**:
    * An area, `10` Fields in diameter slows all within. Every Action taken within costs `+1` AP and movement is reduced by `2` Fields. 
  * **Being Alive**:
    * The sky darkens and it rains all Round. *Please, make it end*. 
* **Corrupt Reality (Arc/Arc)**:
  * A shockwave sends tremors through reality. All in a `20` Field diameter around are affected. Chunks of earth begin to float and warp. The battlefield changes its visage, bending around the Time-Eater. 
  * Level: `5`, AP: `4`, Ob: `2`, Ranged, AoE, Innate
  * `≤ 1`: `6` Psychic; `+2` [Corruption](#corruption); Knock-Back `3` Fields
  * `= 2`: `8` Psychic; `+2` [Corruption](#corruption); Knock-Back `4` Fields
  * `≥ 3`: `10` Psychic; `+3` [Corruption](#corruption); Knock-Back `5` Fields

**Legendary Actions**:
* **Bend Light**:
  * Cause one ability that targets you to be re-directed to another Character, closest to you, picked on [random direction](./strive-core.md#random-direction). 

## Dragons
Dragons are formidable and lonesome creatures and often the stuff of legends. 

### Faery Dragon
These smaller variant of dragon, no larger than a house-cat, possess a high intellect and natural aptitude for magic, able to stay invisible and force all violent thought from nearby minds. They can be reasoned with and have a high disdain for violence. 

Their scales shine iridescently, in a multitude of colors. Their eyes are just as colorful and shine softly. With much shorter snouts and more rounded faces, their features are soft and gentle. Instead of the typical draconic wings they have butterfly-wings that run the entire length of their back and tail. They possess the ability to grasp and finely manipulate objects with their front claws. 

In general, Faery Dragons are very playful and gentle creatures, although also very shy. They often play harmless pranks on other creatures, preferably to those that are smart enough to notice. They will often leave a piece of their hoard as an apology for the inconvenience they caused for their own amusement. They are generally very curious, enjoy watching people living their lives and love hearing stories. 

Like all draconics, they're enthralled by shiny things, like gold and jewelry, but respect others' property and won't knowingly steal. Even so, they will assemble a treasure hoard, hidden with powerful illusion magics - sometimes even in the most ridiculous places, as they don't fear discovery of their illusions. 

* **Power**: Elite, CR: `15`
* **Roles**: Disruptor, Guardian
  * Will always prefer to flee from combat, rather than stay and fight. 
  * A very difficult to pin-down creature. It has a high BI, good amount of defence dice and can turn invisible. 
  * It will use its Elemental Breath only at the utmost need, and only in the hopes of scaring off its foes. 
* **Behavior**:
  * Roams the fringes of civilization, playing harmless pranks on its populace. Will often leave a present as an apology for the prank. 
  * Collects shiny things, ideally from travelers, but without stealing them. Instead, it prefers to trade wisdom and secrets for gold and jewels. 
  * Enjoys watching mortals go about their business and loves hearing fairy-tales. 
* **Tags**: Draconic

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 6   | 4    | 3   | 5     | 5   | 6   |

| BI | Sprint | Stabil | HP  | Stamina | Def | Armor |
| -- | ------ | ------ | --- | ------- | --- | ----- |
| 15 | 5      | 0      | 50  | 10      | 4D  |       |

**Traits**:
* [Glider + Flyer](./strive-core.md#glider--2-points-2-cr)

**Assets**: None

**Skills**:
* **Pacify (Arc/Arc)**:
  * Breathe a sparkling dust that stills all violent thoughts. 
  * Level: `6`, AP: `2`, Ob: `1`, Ranged, AoE `5` cone, Innate
  * `≤ 1`: `8` Piercing
  * `= 2`: `11` Piercing
  * `≥ 3`: `14` Piercing
* **Turn Invisible (Arc/Arc)**:
  * **Concentration**: Become [Invisible](./strive-core.md#invisible).
  * Level: `6`, AP: `1`, Innate
* **Elemental Breath (Tough/Arc)**:
  * Unleash a devastating torrent of elemental energy (based on Elemental Affinity) from your maw, engulfing everything caught in its path.
  * Level: `6`, AP: `4`, Ob: `2`, AoE `8` cone, Innate
  * `≤ 1`: `8` Acid, Burning, Freezing or Electrical
  * `= 2`: `10` Acid, Burning, Freezing or Electrical
  * `≥ 3`: `12` Acid, Burning, Freezing or Electrical
* **Healing Breath (Arc/Arc)**:
  * Unleash a colorful torrent that heals wounds and soothes pain. 
  * Level: `6`, AP: `4`, Ob: `2`, AoE `3` cone, Innate
  * `≤ 1`: `8` HP regain
  * `= 2`: `10` HP regain
  * `≥ 3`: `12` HP regain; Set `1` Active Injury to Treated

### Primal Dragon
Primal Dragons are the classic representatives of the draconic family. Large and proud, yet ultimately feral beasts, they are formidable predators capable of unleashing devastating elemental breath. Their massive bodies are covered in tough, dull-colored scales, while large leathery wings allow them to remain airborne for prolonged periods. Their forelimbs are remarkably versatile, ending in powerful, hand-like claws capable of grasping objects and tearing apart their prey.

Despite their imposing appearance, Primal Dragons are not particularly intelligent. They are driven primarily by instinct, territoriality and an insatiable desire to accumulate shiny objects. To that end, they gather hoards of treasures, although they make little distinction between something genuinely valuable and an otherwise worthless object that happens to catch their eye. Their hoards often contain considerable amounts of gold, silver and jewelry, but may also include all manner of peculiar trinkets.

Fiercely territorial, they defend their hoards with terrible ferocity. They prefer mountainous and otherwise inaccessible locations for their lairs, usually choosing territories that provide ready access to both prey and treasure. They may travel considerable distances to satisfy either desire.

* **Power**: Legendary, CR: `30`
* **Roles**: Artillery, Brawler, Tank
  * A formidable opponent capable of challenging an entire group of PCs on its own.
  * Its greatest strength lies in its combination of considerable durability, devastating elemental attacks and the ability to fly.
  * Its elemental breath can devastate tightly grouped opponents, while its powerful jaws and claws make it equally dangerous in close combat.
  * Best employed as a major boss encounter. Its hoard and territorial nature provide natural motivations for the PCs to confront it.
* **Behavior**:
  * Fiercely territorial. Will attack intruders who approach its territory or attempt to steal from its hoard.
  * Constantly patrols its territory, often circling high above the surrounding landscape.
  * Prefers to engage opponents from the air, using its elemental breath to punish groups before descending to attack vulnerable individuals.
  * Uses its claws to seize prey and its jaws to deliver devastating attacks against individual opponents.
  * Will pursue fleeing intruders for considerable distances, especially when they carry something from its hoard.
  * Has little interest in negotiation, although shiny objects may distract it or temporarily appease its aggression.
* **Tags**: Draconic

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 6   | 4    | 10  | 8     | 3   | 0   |

| BI | Sprint | Stabil | HP  | Stamina | Def | Armor |
| -- | ------ | ------ | --- | ------- | --- | ----- |
| 12 | 7      | 4      | 80  | 16      | 2D  | `8/4/0` Slashing <br> `8/4/0` Piercing <br> `6/3/0` Bludgeoning <br> Immune to chosen Elemental Affinity |

**Traits**:
* [Armored](./strive-core.md#armored--3-points-4-cr)
* [Glider + Flyer](./strive-core.md#glider--2-points-2-cr)
* [Hyperactive + Multi-Initiative](./strive-core.md#hyperactive--1-points-1-cr)
* **Elemental Affinity**:
  * Each Primal Dragon has one elemental affinity. Choose one when creating the creature: Acid, Burning, Freezing or Electrical. Its Elemental Breath will use this Damage type. Also, the dragon is naturally immune to suffering this Damage type itself. 

**Assets**: None

**Skills**:
* **Bite (Agi/Str)**:
  * Bite down on a ST with your massive jaws, capable of crushing even the strongest armor.
  * Level: `6`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `8` Piercing
  * `= 2`: `11` Piercing
  * `≥ 3`: `14` Piercing
* **Claw Sweep (Agi/Str)**:
  * Swing your enormous forelimbs in a wide arc, striking everything caught within reach.
  * Level: `6`, AP: `3`, Ob: `2`, Melee, AoE `5` cone, Innate
  * `≤ 1`: `8` Slashing
  * `= 2`: `10` Slashing
  * `≥ 3`: `12` Slashing
* **Elemental Breath (Tough/Awar)**:
  * Unleash a devastating torrent of elemental energy (based on Elemental Affinity) from your maw, engulfing everything caught in its path.
  * Level: `6`, AP: `4`, Ob: `2`, AoE `8` cone, Innate
  * `≤ 1`: `8` Acid, Burning, Freezing or Electrical
  * `= 2`: `10` Acid, Burning, Freezing or Electrical
  * `≥ 3`: `12` Acid, Burning, Freezing or Electrical

### Salamander
Salamanders are a more primitive variant of dragons, driven almost entirely by instinct rather than wit. Smaller than Wyverns, they nevertheless pose an even greater threat due to their ability to unleash torrents of flame. They are horse-sized, white-colored lizards with large frills running along the entirety of their backs. The cracks between the thick scales covering their bellies glow with a faint orange light, betraying the intense heat emanating from within.

Salamanders prefer colder climates, where their inner fire is less likely to cause them to overheat. They avoid open plains and instead favor mountainous terrain, where they can hide among rocks or in snow and ambush unsuspecting prey. They claim vast territories, which they constantly patrol, but unlike most dragons, they never establish permanent lairs or accumulate treasure hoards. Despite their lack of interest in material possessions, Salamanders are enamored with gold and silver. They swallow precious metals and allow their bodies to melt them down, later regurgitating the molten material as dangerous projectiles.

They tend to reproduce in sporadic bursts, causing them to become dangerous pests in certain years. 

* **Power**: Elite, CR: `15`
* **Roles**: Artillery, Brawler, Tank
  * A dangerous opponent that combines considerable durability with devastating area damage.
  * Its short legs prevent it from effectively employing its claws in combat. Instead, it relies on its powerful jaws and fiery breath.
  * Its ability to spew fire makes approaching it particularly dangerous, while its molten projectiles allow it to threaten opponents at range.
  * Particularly dangerous in confined environments, where avoiding its fiery breath becomes difficult.
  * It has one particular weakness - it can overheat, if exposed to sources of extreme heat. Overheat causes it ever escalating Penalties. 
* **Behavior**:
  * Territorial and aggressive. Will attack intruders that venture into its hunting grounds.
  * Constantly patrols its territory, usually staying close to mountainous terrain.
  * Prefers colder climates and avoids particularly hot environments.
  * Attempts to engulf groups of opponents in flames whenever possible.
  * Uses its molten projectiles against distant or otherwise inaccessible opponents.
  * Will aggressively defend itself but may retreat if severely wounded.
* **Tags**: Draconic

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 4   | 4    | 6   | 5     | 2   | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 9  | 4      | 2      | 50 | 10      | 2D  | Burning Immune <br> `5` Freezing <br> `6/3/0` Slashing <br> `6/3/0` Piercing <br> `4/2/0` Bludgeoning |

**Traits**:
* [Armored](./strive-core.md#armored--3-points-4-cr)
* **Overheatable**:
  * Burning Damage doesn't cause the Salamander harm, but every time Burning Damage is inflicted upon it, it suffers `1` point of **Overheat**. Every Turn, it automatically shrugs off `1` point of Overheat.
  * `3+ Overheat`: The Salamander slows down, noticeably. It now only regains `3` AP every Turn, instead of `4`.
  * `6+ Overheat`: The Salamander's Breath Of Fire and Molten Spit cool down, dealing `3` points of Burning Damage less.
  * `9+ Overheat`: The Salamander's Breath Of Fire becomes unavailable. It now only regains `2` AP every Turn. The Salamander will now attempt to flee the battle. 
  * `12+ Overheat`: The Salamander shuts down. It can no longer use its Breath of Fire, or Molten Spit. It now only regains `1` AP every Turn, but can use its AP to vent heat. Every AP it spends venting, reduces its Overheat by `2` points.

**Assets**: None

**Skills**:
* **Bite (Agi/Str)**:
  * Bite down on a ST with your powerful jaws.
  * Level: `5`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `6` Piercing
  * `= 2`: `9` Piercing
  * `≥ 3`: `12` Piercing
* **Breath Of Fire (Tough/Str)**:
  * Spew a torrent of flames from your maw, engulfing everything caught in an AoE cone in front of you.
  * Level: `5`, AP: `3`, Ob: `2`, AoE `4` cone, Innate
  * `≤ 1`: `5` Burning
  * `= 2`: `8` Burning
  * `≥ 3`: `12` Burning
  * `6+ Overheat`: `-3` Burning Damage.
  * `9+ Overheat`: This ability becomes unavailable.
* **Molten Spit (Tough/Str)**:
  * Regurgitate a glob of molten gold or silver and spit it at a ST, up to `10` Fields away. The projectile is extremely hot and splashes molten metal upon impact.
  * Level: `5`, AP: `2`, Ob: `Opposed`, Ranged: `10`, ST, Innate
  * `≤ 1`: `4` Bludgeoning + `4` Burning
  * `= 2`: `6` Bludgeoning + `6` Burning
  * `≥ 3`: `8` Bludgeoning + `8` Burning
  * `6+ Overheat`: `-3` Burning Damage.
  * `12+ Overheat`: This ability becomes unavailable.

### Wyvern
Wyverns are a more primitive variant of dragons. Unlike their more intelligent kin, they are driven almost entirely by instinct, possessing little more than the cunning necessary to hunt and defend their territory. Their bodies are covered in thick, overlapping scales, and their powerful wings allow them to traverse vast distances with ease. Their jaws are lined with sharp teeth, while their hind legs end in formidable claws capable of tearing through flesh and armor alike. Unlike true dragons, Wyverns cannot breathe fire. Instead, they possess venom glands that allow them to spit poisonous secretions at nearby prey.

Wyverns are territorial predators, and will fiercely defend their hunting grounds against intruders. They prefer to attack from above, using their superior mobility to harass opponents and strike from unexpected angles.

* **Power**: Elite, CR: `15`
* **Roles**: Ambusher, Brawler, Shock-Trooper
  * A highly mobile aerial predator. Its ability to fly allows it to dictate the engagement, choosing when and where to attack.
  * Its thick scales provide considerable protection, while its powerful jaws and claws make it dangerous in close combat.
  * Particularly effective in open environments where it can make full use of its flight.
* **Behavior**:
  * Fiercely territorial. Will attack intruders that venture too close to its lair or hunting grounds.
  * Circles above potential prey, looking for vulnerable or isolated targets.
  * Prefers swooping attacks, using its mobility to strike and then retreat beyond the reach of its victims.
  * Uses its venom against groups of opponents or those who manage to keep their distance.
  * Will pursue fleeing prey relentlessly, but may abandon a fight if seriously wounded.
* **Tags**: Draconic

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 6   | 4    | 7   | 6     | 2   | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 11 | 6      | 2      | 60 | 12      | 3D  | `6/3/0` Slashing <br> `6/3/0` Piercing <br> `4/2/0` Bludgeoning |

**Traits**:
* [Fast](./strive-core.md#fast--2-points-2-cr)
* [Glider + Flyer](./strive-core.md#glider--2-points-2-cr)
* [Armored](./strive-core.md#armored--3-points-4-cr)

**Assets**: None

**Skills**:
* **Bite (Agi/Str)**:
  * Bite down on a ST with your powerful jaws.
  * Level: `5`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `6` Piercing
  * `= 2`: `9` Piercing
  * `≥ 3`: `13` Piercing
* **Rending Talons (Agi/Str)**:
  * Sweep your hind legs forward, tearing into anything caught by your enormous claws.
  * Level: `5`, AP: `3`, Ob: `2`, Melee, AoE `2` cone, Innate
  * `≤ 1`: `5` Slashing
  * `= 2`: `10` Slashing
  * `≥ 3`: `15` Slashing
* **Venom Spit (Agi/Str)**:
  * Spit a glob of poisonous venom in a short, forward arc at a ST.
  * Level: `5`, AP: `2`, Ob: `2`, Ranged: `5`, ST, Innate
  * `≤ 1`: `4` Poison
  * `= 2`: `6` Poison
  * `≥ 3`: `8` Poison; `+1` [Poisoned](./strive-core.md#poisoned)

## Insectoid

### Land Shark
Land Sharks are enormous, worm-like creatures with segmented bodies covered in tough chitin. Their most distinctive feature is a set of three large mandibles, capable of crushing rock and bone with tremendous force.

These creatures are migratory predators, constantly travelling in search of prey. They burrow through soil and relatively soft stone, creating vast networks of tunnels that can extend across considerable distances. Their powerful mandibles allow them to break through harder obstacles when necessary.

Land Sharks usually spend most of their time underground, where they are difficult to detect and even harder to pursue. When prey approaches, they suddenly emerge from the ground and attack with their formidable mandibles. They rarely remain above ground for long, preferring to retreat underground when confronted by serious resistance.

* **Power**: Regular, CR: `10`
* **Roles**: Ambusher
  * A dangerous predator whose primary strength is its ability to strike and disappear.
  * Its powerful mandibles can inflict considerable Damage, but it is not particularly agile or tactically sophisticated.
  * Its tough chitin protects it from physical harm, while its ability to burrow makes it difficult to pin down.
* **Behavior**:
  * Migratory and constantly searching for new hunting grounds.
  * Creates extensive tunnel networks beneath the surface.
  * Prefers to attack from underground, emerging suddenly to catch prey off guard.
  * Uses its mandibles to crush and consume its prey.
  * Will readily retreat underground when outnumbered or seriously threatened.
  * Does not usually pursue prey over long distances above ground.
* **Tags**: Arthropod

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 3   | 3    | 8   | 6     | 1   | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 7  | 4      | 2      | 60 | 12      | 2D  | `8/4/0` Slashing <br> `5/3/0` Piercing |

**Traits**:
* [Armored](./strive-core.md#armored--3-points-4-cr)
* [Burrower](./strive-core.md#burrower--3-points-3-cr) (`4` Fields per AP)

**Assets**: None

**Skills**:
* **Mandible Crush (Str/Tough)**:
  * Snap your three massive mandibles shut around an adjacent ST, crushing it with tremendous force.
  * Level: `3`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `6` Bludgeoning
  * `= 2`: `9` Bludgeoning
  * `≥ 3`: `12` Bludgeoning

### Winged Scolopendra
A Winged Scolopendra is a very large predacious arthropod, resembling a centipede with a pair of frassled, butterfly-like wings. Its face is covered in countless finger-sized holes, from which lightly glowing blue feelers emerge and curl through the air. These feelers are highly prehensile and can seize prey, while the creature's many spiny legs make for formidable weapons.

Winged Scolopendrae are completely blind. Instead, they rely on an exceptionally acute sense of smell and hearing to locate their prey and navigate their environment. They are primarily found underground and rarely, if ever, venture above ground.

* **Power**: Regular, CR: `7`
* **Roles**: Ambusher, Brawler, Disruptor
  * Relies on its sense of smell and hearing to locate prey, often lying in wait before striking.
  * Uses its feelers to seize a target and dissolve it with acid.
  * Can glide down from elevated positions to reach prey or reposition.
  * Is easily evaded by creatures that stay beyond its olfactory range or successfully mask their scent, while staying silent.
* **Behavior**:
  * Predatory and territorial, usually inhabiting dark underground environments.
  * Hunts by detecting the scent of nearby creatures and pursuing them relentlessly.
  * Does not distinguish between prey and other creatures by sight, instead relying entirely on scent and other sensory cues.
* **Tags**: Arthropod

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 4   | 4    | 6   | 5     | 1   | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 9  | 4      | 0      | 50 | 10      | 2D  |       |

**Traits**:
* **Blind**: The creature is completely blind and cannot perceive visual stimuli. It instead relies on its sense of smell and hearing to detect other creatures:
  * It automatically detects and pinpoints all creatures within `5` Fields, regardless of attempts to remain hidden.
  * Creatures within `10` Fields, but farther than `5` Fields away, must succeed at a Stealth Test at Ob `3` to remain undetected.
  * Creatures beyond `10` Fields cannot be detected by smell, but by hearing, and must succeed a Stealth Test at Ob `2` to remain undetected. The maximum range of its hearing is up to the environment you find it in. 
* [Glider](./strive-core.md#glider--2-points-2-cr): The creature can glide at its normal movement speed, but only from higher to lower elevation. It does not suffer Damage from falling.

**Assets**: None

**Skills**:
* **Spiny Leg Assault (Agi/Str)**:
  * Drive the creature's many spiny legs into a target, piercing through flesh and armor.
  * Level: `3`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `4` Piercing
  * `= 2`: `8` Piercing
  * `≥ 3`: `12` Piercing
* **Caustic Feelers (Agi/Str)**:
  * Seize a target with the creature's prehensile feelers, enveloping it in a corrosive secretion. The target suffers Acid Damage and becomes [Grappled](./strive-core.md#grappled). Only one target may be held at a time. The creature can still use Spiny Leg Assault while maintaining its grip.
  * The target can escape by winning an Opposed Unarmed Combat Test against the Scolopendra, which it opposes with *this* ability.
  * Level: `5`, AP: `2`, Ob: `Opposed by Unarmed Combat`, Melee, ST, Innate
  * `≤ 1`: `4` Acid
  * `= 2`: `6` Acid
  * `≥ 3`: `8` Acid

## Demons
Beings from a hostile world that exists in parallel to our own, Demons are as vile and cruel as their home. These are some of the worst monsters any adventurer may have to face and represent an end-game level threat. 

Thankfully, these horrid creatures cannot pass into our world easily. They require assistance to this end - [Demonologists](#demonology-arcwit) may summon them, or wherever violent storms of the Arcanosphere grow too fierce, enough magical potential may tear rifts into our existence, allowing all manner of unspeakable horror to pass through.

All Demons are of an Arcane nature and possess powers foreign to this world. 

### Demon Hostility
[Dominated](#demonology-arcwit) Demons do not have access to Hostility!

#### Consuming Rage
**`-5` Hostility**: The Demon begins to burn with unconsolable hatred. Its body is covered in unnatural flame that deals `3` Burning Damage to all creatures adjacent to it. However, the Demon *also* suffers the Damage every Turn. 

#### Molten Envy
**`-15` Hostility**: All who fail a Self-Control Ob `2` Test in a `5` Field radius around the Demon are struck with a fierce and terrible jealousy. They *alone* are meant to fight and prevail against this foe and will refuse any and all aid and also refuse to assist others!

### Major Demon Hostility
All major Demons have access to the following Hostility Actions. Theirs is a terrible power.

#### Hell On Earth
**`-20` Hostility**: The Demon stops and slams into the ground, flames dancing from its body, before the floor beneath it erupts with jets of flame. The environment, in a `20` Field AoE diameter, turns into a Demonic hell pit! The effect lasts `4` Rounds.

All non-Demonic creatures are set on fire and suffer `4` Burning Damage every Turn! 

#### Darkness Is Coming!
**`-20` Hostility**: An unnatural darkness creeps from the Demon, enshrouding all in a `20` Field AoE diameter around it! Seeing in this blackness is impossible and all Tests that rely on sight are `+2` Ob harder to succeed! However, the Demon's eyes glow in the dark, like a sinister beacon. Though its form is hidden in the darkness, its location is always plain to see, as if it wanted its victims to know. The effect lasts `4` Rounds.

#### Drown In Grief!
**`-20` Hostility**: The environment deforms and grows limbs that grasp blindly, faces contorted in fear and pain and toothy mouths that clatter hungrily, in a `20` Field AoE diameter around the Demon. All terrain is considered Difficult Terrain and anyone who stands still, will be grabbed by the wayward limbs and thus [Rooted](./strive-core.md#rooted), until they free themselves at the cost of `2` AP. At the start of their Turn, when a creature is Rooted by the limbs, they will drag the creature down, making them [Prone](./strive-core.md#prone) and strangling them, for `5` Bludgeoning Damage. 

### Lesser Demons

#### Lesser Demon of Hatred
This minor Demon is a horned mass of bulging muscle and covered in eternal flame. It is bipedal, with large claws and obsidian, scaly skin.

* **Power**: Elite, CR: `20`
* Summoning Ob: `3`, `3` Rounds, Requirements: `3` Bulk worth of [Abyssalite](#abyssalite)
* **Roles**: Brawler, Shock-Trooper, Tank
  * Lesser Demons of Hatred often accompany or are summoned by a loose Greater Demon of Hatred.
  * These lesser demons have great staying-power and single-target Damage. 
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and inconsolable. 
* **Tags**: Demon, Elemental

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 3     | 3     | 6     | 6     | 2     | 8     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 8      | 5      | 3      | 60  | 12         | 1      | Burning Immune <br> `-5` Freezing <br> `8/4/0` Slashing <br> `6/3/0` Piercing <br> `4/2/0` Bludgeoning <br> `4/2/0` Acid |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Leaper](./strive-core.md#leaper--3-points-3-cr)

**Assets**: None

**Skills**:
* **Breath Of Fire (Tough/Arc)**:
  * Breathe flame in a `3` Field AoE cone. 
  * Level: `4`, AP: `3`, Ob: `2`, AoE, Innate
  * `≤ 1`: `4` Burning
  * `= 2`: `6` Burning
  * `≥ 3`: `9` Burning
* **Charge (Str/Tough)**:
  * Charge at a ST, knocking them back and engulfing them in flame.
  * Level: `5`, AP: `3`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `5` Bludgeoning + `5` Burning; Knocked back `2` Fields
  * `= 2`: `6` Bludgeoning + `6` Burning; Knocked back `3` Fields
  * `≥ 3`: `8` Bludgeoning + `8` Burning; Knocked back `5` Fields
* **Claw Strike (Agi/Str)**:
  * Strike with burning claws at a ST.
  * Level: `5`, AP: `3`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `8` Slashing + `6` Burning
  * `= 2`: `10` Slashing + `8` Burning
  * `≥ 3`: `13` Slashing + `10` Burning

#### Dread Guard
This minor Demon towers above and punishes foes with reckless abandon. One of its bony arms morphs into a shield of bone, the other into a wicked blade.

* **Power**: Regular, CR: `10`
* Summoning Ob: `3`, `3` Rounds, Requirements: `3` Bulk worth of [Abyssalite](#abyssalite)
* **Roles**: Shock-Trooper, Tank
  * Capable of defending itself with its bone shield, it retaliates against any and all foes who attempt to strike it, with astonishing force.
  * When hurt, its blood will harm its Attacker.
  * Even when defeated, this Demon's Death Rattle lets them remain a threat, one final time. 
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and irredeemable. 
* **Tags**: Demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 3     | 3     | 5     | 5     | 2     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 8      | 4      | 3      | 50  | 10         | 3      |                   |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Danger Blood (1D6 Burning)](./strive-core.md#danger-blood--1-point-2-cr)
* [Death Rattle (Reprisal)](./strive-core.md#death-rattle--2-points-3-cr)

**Assets**: None

**Skills**:
* **Wicked Blade Strike (Agi/Str)**:
  * Strike at a ST with your blade-like arm.
  * Level: `4`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `6` Slashing
  * `= 2`: `8` Slashing; `+1` [Bleeding](./strive-core.md#bleeding)
  * `≥ 3`: `10` Slashing; `+2` [Bleeding](./strive-core.md#bleeding)
* **Retaliate (Agi/Str)**:
  * **Reaction**: When being Attacked, immediately launch a free Counter-Attack with your Wicked Blade Strike. But in doing so, allow one *other* Character than the one you're retaliating against to *also* launch a free and immediate Counter-Attack against *you*! You cannot Retaliate against that other Character - the chain of Counter-Attacks ends with them. 
* **Vomit Blood (Agi/Tough)**:
  * Cough up a blast of your own blood, its Demonic fire will burn all in a `3` Field AoE cone.
  * Level: `3`, AP: `3`, Ob: `1`, Ranged, AoE, Innate
  * `≤ 1`: `3` Burning
  * `= 2`: `5` Burning
  * `≥ 3`: `7` Burning

#### Faceless Hunter
This minor Demon looks similar to a pale, muscular man, but its head is elongated, lacks any facial features, save a teeth-lined maw and reptilian nostrils. The upper head is covered by a blood-stained wicker mask. Each hand holds a rusty sickle and trophies taken from its victims adorn its body. When it moves, it does so more like a beast, than man. 

* **Power**: Regular, CR: `12`
* Summoning Ob: `3`, `3` Rounds, Requirements: `8` Bulk worth of [Abyssalite](#abyssalite)
* **Roles**: Ambusher, Sentry, Shock-Trooper, Disruptor
  * Though blind, it has excellent senses of smell and hearing. Avoiding it will require clever maneuvering. 
  * Its ability to hide makes it a dangerous foe to be surprised by. 
  * It is very agile and fast, can jump over foes and Damage them, Leg Sweep them or Drop Kick them. 
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and irredeemable. 
* **Tags**: Demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 6     | 6     | 4     | 4     | 3     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 15     | 5      | 0      | 40  | 8          | 3      |                   |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Fast (+2)](./strive-core.md#fast--2-points-2-cr)
* [Hyperactive + Multi-Initiative](./strive-core.md#hyperactive--1-points-1-cr)
* [Leaper + Dervish](./strive-core.md#leaper--3-points-3-cr)

**Assets**: It may have the odd trinket - still attached to the remains of its former host. 

**Skills**:
* **Observation**: Level `5`
* **Stealth**: Level `5`
* **Drop Kick (Agi/Tough)**:
  * Jump into a ST, up to `3` Fields far, and knock them `Str` Fields away from you.
  * Level: `4`, AP: `3`, Ob: `Opposed`, Melee, AoE, Innate
* **Leg Sweep (Agi/Str)**:
  * Sweep the legs of two adjacent creatures, knocking them [Prone](./strive-core.md#prone). 
  * Level: `4`, AP: `2`, Ob: `Opposed`, Melee, AoE, Innate
* **Sickle Strike (Agi/Agi)**:
  * Strike at a ST with your sickles.
  * Level: `4`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `3` Slashing
  * `= 2`: `4` Slashing; `+1` [Bleeding](./strive-core.md#bleeding)
  * `≥ 3`: `5` Slashing; `+2` [Bleeding](./strive-core.md#bleeding)

#### Lesser Wendigo
This minor Demon appears like a half-rotted and calcified, large, bipedal Deer. Red eyes and vicious claws plainly demonstrate its rage-filled nature. 

* **Power**: Regular, CR: `10`
* Summoning Ob: `3`, `3` Rounds, Requirements: `6` Bulk worth of [Abyssalite](#abyssalite)
* **Roles**: Ambusher, Shock-Trooper
  * As it can jump through the shadows, this can be a very unpredictable and dangerous foe. In a moment, it can appear behind a victim and tear into them with its claws. 
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and inconsolable. 
  * This variant in particular stalks the shadows and prefers to strike from the deepest, darkest reaches of their environment. 
* **Tags**: Demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 5     | 3     | 3     | 3     | 2     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 10     | 4      | 0      | 30  | 6          | 3      |                   |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)

**Assets**: None

**Skills**:
* **Claw Strike (Agi/Str)**:
  * Strike at two adjacent MST with your claws.
  * Level: `4`, AP: `2`, Ob: `Opposed`, Melee, MST, Innate
  * `≤ 1`: `4` Slashing
  * `= 2`: `6` Slashing
  * `≥ 3`: `9` Slashing
* **Shadow-Jump (Arc/Arc)**:
  * Diffuse into a burst of darkness, and re-appear in anoter location, up to `10` Fields away.
  * AP: `1`, Innate
* **Breath Of Death (Tough/Tough)**:
  * Breathe darkness in a `3` Field AoE cone. 
  * Level: `4`, AP: `3`, Ob: `2`, AoE, Innate
  * `≤ 1`: `1` Pure
  * `= 2`: `3` Pure
  * `≥ 3`: `5` Pure

#### Possessed Zombie
This minor Demon has been forced into the body of a Zombie. It has deformed, as if multiple bodies were merged into one, with multiple heads growing out of each other and the torso, and multiple pairs of arms sticking out, grasping at nothing. 

* **Power**: Regular, CR: `8`
* Summoning Ob: `2`, `2` Rounds, Requirements: `3` Bulk worth of [Abyssalite](#abyssalite), a [Zombie](#zombie)
* **Roles**: Brawler, Multiplier
  * Stronger and more dangerous than a regular Zombie, with a few tricks to surprise foes with. 
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and inconsolable. 
* **Tags**: Demon, undead

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 3     | 6     | 5     | 2     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 7      | 3      | 0      | 50  | 10         | 1      |                   |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Regenerator](./strive-core.md#regenerator--5-points-3-cr)
* [Death Rattle (Splitter)](./strive-core.md#death-rattle--2-points-3-cr)

**Assets**: None

**Skills**:
* **Batter (Agi/Str)**:
  * Strike at two adjacent MST with your fists.
  * Level: `4`, AP: `3`, Ob: `Opposed`, Melee, MST, Innate
  * `≤ 1`: `5` Bludgeoning
  * `= 2`: `7` Bludgeoning
  * `≥ 3`: `10` Bludgeoning
* **Spew Acid (Agi/Awar)**:
  * Spew acid in a `2` Field AoE cone.
  * Level: `3`, AP: `2`, Ob: `1`, AoE, Innate
  * `≤ 1`: `4` Acid
  * `= 2`: `6` Acid
  * `≥ 3`: `9` Acid
* **Moldy Breath (Awar/Tough)**:
  * Cough a deathly mold in a `2` Field AoE cone.
  * Level: `3`, AP: `2`, Ob: `1`, AoE, Innate
  * `≤ 1`: `4` Poison
  * `= 2`: `6` Poison
  * `≥ 3`: `9` Poison

**Legendary Actions**:
* **Trample**:
  * Run up to `6` Fields far, knocking aside all other Characters by `1` Field, once per Round. 
* **Rise Again**:
  * Defy death once more, losing all Injuries and regaining all HP. Can only happen once. 
* **Demon Freedom**:
  * A [Spineling](#spineling) bursts forth, in a spectacular explosion of blood, acid and gore, dealing `6` Acid Damage to all in a `5` Field diameter AoE around. The Possessed Zombie dies in the process. This can only happen once and only when below half HP. 

#### Ravenling
This minor Demon resembles a raven, but is deformed - it lacks legs, its beak is much too large and it has dozens of black eyes randomly dotting its skull. Its spotty plumage is wild and ungroomed. 

* **Power**: Feeble, CR: `3`
* Summoning Ob: `1`, `2` Rounds, Requirements: `3` Bulk worth of [Abyssalite](#abyssalite)
* **Roles**: Disruptor, Guardian
  * It is slow and will mostly stay close to an ally it can guard.
  * Will use CAW whenever possible to interrupt Attacks on an adjacent ally. 
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and inconsolable. 
* **Tags**: Demon, avian

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 4     | 2     | 1     | 2     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 8      | 1      | 0      | 10  | 2          | 1D     |                   |

**Traits**:
* [Shambler](./strive-core.md#shambler-2-points--2-cr)

**Assets**: None

**Skills**:
* **Peck (Agi/Awar)**:
  * Peck at a ST. 
  * AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `4` Piercing
  * `= 2`: `5` Piercing
  * `≥ 3`: `7` Piercing
* **CAW (Agi/Awar)**:
  * **Reaction**: Upon an adjacent ally being Attacked, throw yourself at the Attacker, and interrupt their Action, which never comes to pass. Cannot be used against [Counter-Attacks](./strive-core.md#counter-attack). 
  * AP: `2`, Ob: `1`, Melee, ST, Innate
  * `≤ 1`: `2` Piercing; Knock-back `1` Field
  * `= 2`: `4` Piercing; Knock-back `2` Fields
  * `≥ 3`: `7` Piercing; Knock-back `3` Fields

#### Spineling
This minor Demon is a canid-esque quadruped covered in countless bony spines, like a porcupine. It lacks fur, its skin is pallid and sunken, stretched taut across its bones. 

* **Power**: Regular, CR: `8`
* Summoning Ob: `1`, `2` Rounds, Requirements: `3` Bulk worth of [Abyssalite](#abyssalite)
* **Roles**: Artillery
  * A Damage dealer that stays out of melee as best it can. Besides its ranged Attack, it lacks any utility, but it is hard to hit and has great mobility as it can leap. 
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and inconsolable. 
* **Tags**: Demon, canine

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 6     | 4     | 2     | 3     | 2     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 12     | 4      | 0      | 30  | 6          | 3      |                   |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Leaper](./strive-core.md#leaper--3-points-3-cr)

**Assets**: None

**Skills**:
* **Shoot Spine (Agi/Awar)**:
  * Shoot a spine from your back at a ST, up to `10` Fields away. 
  * AP: `2`, Ob: `Opposed`, Ranged, ST, Innate
  * `≤ 1`: `4` Piercing
  * `= 2`: `5` Piercing
  * `≥ 3`: `6` Piercing

#### Taskmaster
This minor Demon appears to be some sort of stone-golem. Molten lava drips from the ridges and cracks in is limbs.

* **Power**: Regular, CR: `12`
* Summoning Ob: `3`, `3` Rounds, Requirements: `8` Bulk worth of [Abyssalite](#abyssalite)
* **Roles**: Commander, Supporter, Tank
  * Its commands are absolute and it *will* have dominion over all it can. 
  * Thanks to its stone-form it is naturally armored against all but Bludgeoning Damage. It does not suffer Flanking. 
* **Behavior**: 
  * This peculiar variant seems more interested in dominating its foes, than destroying them. There is a strange, calculating cunning in its actions. 
* **Tags**: Demon, elemental

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 3     | 3     | 4     | 5     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 10     | 3      | 2      | 40  | 8          | 1      | `8` against all **except** Bludgeoning; `-5` Bludgeoning |

**Traits**: 
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Insurmountable](./strive-core.md#insurmountable--3-points-4-cr)

**Assets**: None

**Skills**:
* [Self-Control (Tough/Wit)](./strive-core.md#self-control-toughwit): Level `4`
* **Obey! (Tough/Wit)**:
  * **Concentration (3)**: Command any ST, up to `6` Fields away, to obey you! Their will is no longer their own. Commands are given telepathically, at the cost of `1` AP. 
  * Level: `4`, AP: `3`, Ob: `Opposed by Self-Control`, Ranged, ST, Innate
* **Serve Harder!**:
  * If dominating another creature's mind, bolster it, at the cost of its health.
  * AP: `3`, Ob: `1`, Ranged, ST, Innate
  * `≤ 1`: Your servant must immediately move towards a foe, up to `4` Fields far, which may provoke Opportunity Attacks, and also suffers `2` Psychic Damage.
  * `= 2`: Your servant gets an immediate Turn, and must fulfill your command, but also suffers `5` Psychic Damage.
  * `≥ 3`: Your servant gets an immediate Turn, with `+2` AP, and must fulfill your command, but also suffers `8` Psychic Damage.
* **Whip Strike (Agi/Str)**:
  * Strike a ST, up to `3` Fields away, with your stone-whip. 
  * Level: `3`, AP: `2`, Ob: `Opposed`, Ranged, ST, Innate
  * `≤ 1`: `2` Bludgeoning
  * `= 2`: `4` Bludgeoning
  * `≥ 3`: `6` Bludgeoning

### Greater Demons
Greater Demons are serious threats that will take an enormous effort to take down. They have multiple Legendary Actions, unfair abilities and are extremely resilient. They are designed to be end-game boss monsters. 

#### Greater Demon Of Hatred
This major Demon is a horned hulking mass of bulging muscle and covered in eternal flame. It is bipedal, with large claws and obsidian, scaly skin.

* **Power**: Legendary, CR: `40`
  * Intended as a boss encounter, this creature has two phases. When its HP are depleted for the first time, it enters its second stage. In the second stage, it regains all HP, becomes enraged and starts burning up.
  * This legendary monster is an **end-game level threat** - unprepared PCs **will perish**. 
* Summoning Ob: `6`, `6` Rounds, Requirements: [Swirly Malevite Orb](#malevite) or greater
* **Roles**: Brawler, Disruptor, Tank
  * The Greater Demon Of Hatred is a legendary Demon. It does not yield and shows no quarter.
  * It is great at crowd control, and has several AoE Damage abilities. 
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and inconsolable. 
* **Tags**: Demon, Elemental

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 3     | 3     | 8     | 10    | 2     | 8     |

**Assets**: None

##### First Stage
Flames dance across the Demon's obsidian skin and it roars with ferocity - yet also with restraint. 

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 8      | 5      | 6      | 100 | 20         |        | Burning Immune <br> `-5` Freezing <br> `8` Slashing <br> `6` Piercing <br> `6` Bludgeoning <br> `6` Acid |

**Traits**: [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr); [Leaper](./strive-core.md#leaper--3-points-3-cr); [Danger Blood (Burning)](./strive-core.md#danger-blood--1-point-2-cr); [Hyperactive + Multi-Initiative](./strive-core.md#hyperactive--1-points-1-cr)

**Skills**:
* **Breath Of Fire (Tough/Arc)**:
  * Breathe flame in a `5` Field AoE cone. 
  * Level: `8`, AP: `4`, Ob: `2`, AoE, Innate
  * `≤ 1`: `8` Burning
  * `= 2`: `9` Burning
  * `≥ 3`: `10` Burning
* **Claw Strike (Agi/Str)**:
  * Strike with fiery claws at everything in a `3` Field AoE cone.
  * Level: `8`, AP: `2`, Ob: `2`, Melee, AoE, Innate
  * `≤ 1`: `10` Slashing + `4` Burning
  * `= 2`: `13` Slashing + `5` Burning
  * `≥ 3`: `18` Slashing + `6` Burning
* **Fissure (Str/Arc)**:
  * Strike at the ground and cause molten earthen spikes to erupt in a straight AoE line, up to `8` Fields far, piercing foes and setting them on fire, before melting into harmless sludge. 
  * Level: `8`, AP: `4`, Ob: `2`, AoE, Innate
  * `≤ 1`: `8` Piercing + `4` Burning
  * `= 2`: `10` Piercing + `5` Burning
  * `≥ 3`: `12` Piercing + `6` Burning
* **Eruption (Tough/Arc)**:
  * **Reaction**: Once per Round, upon being Attacked, flames erupt from your body, pushing back all in a `10` Field diameter around you and leaving a flame field in a `10` Field diameter around, that lasts `3` Rounds. The flame field deals `6` Burning Damage per Tick. 
  * Level: `6`, AP: `2`, Ob: `3`, AoE, Innate
  * `≤ 1`: Knock-Back `3` Fields; `4` Burning Damage
  * `= 2`: Knock-Back `5` Fields; `6` Burning Damage
  * `≥ 3`: Knock-Back `8` Fields; `9` Burning Damage

**Legendary Actions**:
* **Ignore Damage**:
  * Once a Round, ignore an [Instance of Damage](./strive-core.md#damage--effects). 
* **Shrug It All Off**:
  * Once per Combat, if you have a combined total of at least `6` points of Health Conditions, remove all of them. 
* **Building Hatred**:
  * Whenever a PC successfully Attacks you, regain `2` AP. 

##### Second Stage
The Demon's form vanishes in a sea of fire, which rages and roars with unbridled aggression, furiously reaching for foes. 

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 8      | 5      | 6      | 100 | 20         |        | Burning Immune <br> `8` Slashing <br> `6` Piercing <br> `6` Bludgeoning <br> `6` Acid |

**Traits**: 
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Leaper](./strive-core.md#leaper--3-points-3-cr)
* [Unstoppable Hatred](#unstoppable-hatred)

**Skills**:
* **Breath Of Hate (Tough/Arc)**:
  * Breathe flame in a `3` Field AoE cone. 
  * Level: `8`, AP: `4`, Ob: `2`, AoE, Innate
  * `≤ 1`: `6` Burning; Knock-Back `2` Fields
  * `= 2`: `8` Burning; Knock-Back `3` Fields
  * `≥ 3`: `10` Burning; Knock-Back `4` Fields
  * `Rage >= 3`: Increase the AoE to a `8` Field AoE cone. 
* **Claw Strike (Agi/Str)**:
  * Strike with red-hot claws at everything in a `3` Field AoE cone.
  * Level: `8`, AP: `2`, Ob: `2`, Melee, AoE, Innate
  * `≤ 1`: `10` Slashing + `6` Burning; Knock-Back `3` Fields
  * `= 2`: `12` Slashing + `6` Burning; Knock-Back `4` Fields
  * `≥ 3`: `14` Slashing + `6` Burning; Knock-Back `5` Fields
  * `Rage >= 3`: May now immediately and freely lunge toward one target after the Attack, up to `5` Fields far, provoking **no** Opportunity Attacks. 
* **Flaming Whip (Tough/Arc)**:
  * Whip solid flame at a ST, up to `10` Fields away, and draw them closer.
  * Level: `6`, AP: `1`, Ob: `Opposed`, Ranged, ST, Innate
  * `≤ 1`: Pull `6`; `4` Burning Damage
  * `= 2`: Pull `7`; `6` Burning Damage
  * `≥ 3`: Pull `8`; `9` Burning Damage
  * `Rage >= 3`: The target is now also knocked [Prone](./strive-core.md#prone). 

**Legendary Actions**:
* **Shrug It All Off**:
  * Once per Combat, if you have a combined total of at least `6` points of Health Conditions, remove all of them. 
* **Stop Heroism**:
  * Once per Combat, prevent or end a Heroic Act's effects. 

###### Unstoppable Hatred
At the start of every Round, lose `5` HP and build up `+1` Rage. Every time you are Attacked, build up `+1` **Rage**. 
* `Rage >= 4`: Heal up to `30` HP and shrug off `1` point of every negative Health Condition. 
* `Rage >= 6`: You may now launch a free Counter-Attack every time you are Attacked.
* `Rage >= 10`: Once per Round, at the cost of `4` AP, you may now summon a [Lesser Demon of Hatred](#lesser-demon-of-hatred) to your side. 

Nothing will stop the Demon's fire, and it *will* have ***revenge***. 

#### Greater Wendigo
This major Demon looks like a massive half-rotted and calcified, hunched bipedal Deer. Multiple pairs of red eyes and vicious claws twitch hungrily, as bony wings contrast the eerily majestic antlers.

* **Power**: Legendary, CR: `25`
* Summoning Ob: `5`, `6` Rounds, Requirements: [Swirly Malevite Orb](#malevite) or greater
* **Roles**: Ambusher, Shock-Trooper
  * The Greater Wendigo is a legendary Demon. It does not yield and shows no quarter.
  * As it can jump through the shadows, this can be a very unpredictable and dangerous foe. In a moment, it can appear behind a victim and tear into them with its claws. 
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and inconsolable. 
* **Tags**: Demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 5     | 3     | 6     | 8     | 2     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 10     | 6      | 3      | 80  | 16         | 3D     |                   |

**Traits**: 
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Glider](./strive-core.md#glider--2-points-2-cr)
* [Leaper](./strive-core.md#leaper--3-points-3-cr)
* [Forceful](./strive-core.md#forceful--1-points-1-cr)
* [Hyperactive + Multi-Initiative](./strive-core.md#hyperactive--1-points-1-cr)
* [Growing Darkness](#growing-darkness)

**Assets**: None

**Skills**:
* **Claw Strike (Agi/Str)**:
  * Strike at everything in a `3` Field AoE cone.
  * Level: `5`, AP: `2`, Ob: `2`, Melee, AoE, Innate
  * `≤ 1`: `4` Slashing
  * `= 2`: `8` Slashing
  * `≥ 3`: `12` Slashing
* **Breath Of Death (Tough/Tough)**:
  * Breathe darkness in a `5` Field AoE cone. 
  * Level: `5`, AP: `3`, Ob: `2`, AoE, Innate
  * `≤ 1`: `3` Psychic
  * `= 2`: `4` Psychic; All victims whose Self-Control is `≤ 2` become Terrified of you! 
  * `≥ 3`: `8` Psychic; All victims whose Self-Control is `≤ 3` become Terrified of you! 
* **Call Prey (Arc/Arc)**:
  * With a terrible inverted howl, Force-Move all others, in a `10` Field diameter AoE around you, towards you by `5` Fields, who suffer `2` Psychic Damage. You cannot suffer impact Damage from this. 
  * Level: `5`, AP: `2`, Ob: `2`, AoE, Innate

**Legendary Actions**:
* **Shadow-Jump**:
  * Once a Round, diffuse into a burst of darkness, and re-appear in anoter location, up to `15` Fields away. Can be used to avoid Damage.
* **Create Thorns**:
  * Once a Round, at the cost of `1` AP, cover a `5` diameter AoE area in thorns that count as difficult terrain and cause `3` Piercing Damage to all who move over it, once for each Field of movement. The Greater Wendigo is exempt from these penalties. The thorn fields last `3` Rounds. 

###### Growing Darkness
At the start of every Round, build up `+1` Darkness and place Unnatural Darkness in a `3` Field AoE diameter in a spot of your choosing, up to `10` Fields far away. The Unnatural Darkness lasts until the end of Combat, or your death. 
* `Darkness >= 2`: When you stand in Unnatural Darkness, you now have `4D` Defense.
* `Darkness >= 4`: Foes who stand in Unnatural Darkness, suffer `3` Psychic Damage every Tick. 
* `Darkness >= 6`: When you stand in Unnatural Darkness, gain `+1` Edge at the start of every Round.
* `Darkness >= 8`: Once per Combat, summon a [Lesser Wendigo](#lesser-wendigo) to your side, which emerges from a spot of Unnatural Darkness.
* `Darkness >= 10`: Once per Round, when you stand in Unnatural Darkness, you may now ignore one [Instance of Damage](./strive-core.md#damage--effects).

The Demon grows ever more elusive, as the darkness around it thickens. Linger too long, and the shadows will consume you. 

#### Greater Demon of Engorgement
This major Demon is a a quadrupedal mass of swollen flesh, with a massive and tooth-lined maw with an insatiable appetite for flesh. 

* **Power**: Legendary, CR: `30`
* Summoning Ob: `6`, `6` Rounds, Requirements: [Swirly Malevite Orb](#malevite) or greater
* **Roles**: Disruptor, Shock-Trooper, Tank
  * This is a legendary Demon that will inexorably devour anything it can get its grubby hands on. 
  * Its particular deviousness stems from the ability to scoff a single foe whole. 
  * Deadly Poison and Acid Attacks.
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and inconsolable. 
  * Always in search of *more* food.
* Combat:
  * **Always** tries to Devour *someone*. Will stay close to foes. 
  * When surrounded, uses Release Noxious Fumes. Otherwise, will use Regurgitate and Chomp
* **Tags**: Demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 3     | 3     | 8     | 10    | 3     | 6     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 6      | 3      | 200 | 20         | 2D     |                   |

**Traits**: 
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr); 

**Assets**: None

**Skills**:
* **Chomp (Agi/Str)**:
  * Chomp down on up to `2` MST with your massive maw. 
  * Level: `5`, AP: `3`, Ob: `2`, AoE, Innate
  * `≤ 1`: `6` Piercing
  * `= 2`: `8` Piercing
  * `≥ 3`: `12` Piercing
* **Devour (Str/Tough)**:
  * Devour a ST whole, for `2` Rounds. They suffer `6` Acid Damage at the start of your Turn and are considered [Grappled](./strive-core.md#grappled), and untargetable. They cannot Attack you from within, but can attempt to break free with an opposed Strength Test. 
  * AP: `2`, ST, Melee, Innate
* **Release Noxious Fumes (Tough/Arc)**:
  * Some half-digested *food's* rotting remains within you are emanating a noxious fume. All in a `5` Field AoE radius around you are affected.
  * Level: `5`, AP: `3`, Ob: `2`, AoE, Innate
  * `≤ 1`: `7` Poison; Knock-Back `3` Fields
  * `= 2`: `9` Poison; Knock-Back `4` Fields
  * `≥ 3`: `12` Poison; Knock-Back `5` Fields
* **Regurgitate (Awar/Tough)**:
  * Throw up some half-digested remains of some poor sap, up to `10` Fields far. 
  * Level: `5`, AP: `2`, Ob: `2`, Ranged, AoE, Innate
  * `≤ 1`: `8` Acid
  * `= 2`: `10` Acid
  * `≥ 3`: `13` Acid

**Legendary Actions**:
* **Did I Eat That?**:
  * Once per Round, regurgitate `1` [Zombie](#zombie), who joins the fight on your side. Can only have up to `4` Zombies on the field through this Ability. 
* **Do You Smell That?**:
  * **Reaction**: Interrupt a foe's Action, make them lose `1` AP and force them to run away from you, up to `4` Fields far. Can be used once per Round, at any time. 

**Hostility Actions**:
* [I don't Bleed](./strive-core.md#i-dont-bleed--5-points-6-cr)

#### Doom Bringer
This major Demon is a pale biped, without a head and many pairs of arms symmetrically sticking out of its body. When it unfolds the last arm, doom is upon us all. 

* **Power**: Legendary, CR: `30`
* Summoning Ob: `6`, `6` Rounds, Requirements: [Swirly Malevite Orb](#malevite) or greater
* **Roles**: Disruptor, Tank, Trapper
  * This is a legendary Demon that must be stopped before it can finish its Ritual. For if you don't, it will enact a terrible vengeance. This is essentially a timed encounter. If it is not stopped in time, it will cause great harm. 
  * It can Force-Move foes and litter the battlefield with hazards, which is a deadly combination. 
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and inconsolable. 
  * When not agitated, it always keeps its `12` pairs of arms folded. 
  * In Combat, prepares the battlefield with Prepare For Hell and when enemies get too close, uses Shake Ground to knock them away. Otherwise, always tries to use Count Down or Terrible Reprisal when it is available. 
* **Tags**: Demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 2     | 6     | 10    | 2     | 6     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 6      | 6      | 3      | 100 | 20         | 2D     | Half to all       |

**Traits**: 
* [Hyperactive + Multi-Initiative](./strive-core.md#hyperactive--1-points-1-cr)
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Shambler](./strive-core.md#shambler-2-points--2-cr)

**Assets**: None

**Skills**:
* **Count Down (Arc/Arc)**:
  * Unfold one of your `12` pairs of arms. When all are unfolded, enact Terrible Reprisal.
  * AP: `3`, Innate
* Shake Ground (Arc/Arc):
  * Stomp the ground and make it tremble. All in a `10` Field radius around are knocked into a random direction. 
  * Level: `5`, AP: `4`, Ob: `2`, AoE, Innate
  * `≤ 1`: Knock-Back `3` Fields
  * `= 2`: Knock-Back `4` Fields
  * `≥ 3`: Knock-Back `5` Fields
* **Prepare For Hell (Arc/Arc)**:
  * **Sustained**: Place up to `3` columns of flame, up to `20` Fields far away. Each is `2` Fields in diameter, `6` Fields tall and will deal `8` Burning Damage per Tick.
  * Level: `4`, AP: `3`, Innate
* **Terrible Reprisal (Arc/Arc)**:
  * Another pair of unfolded hands claps together and remains so. The next time this ability is used, the next pair claps together. Each has a different and ever stronger effect. Once all hands have clapped, they unfold and the cycle repeats. 
    * `1st` pair: The reverberation of the clap resonates within all in a `100` Field radius around. They suffer `+1` Bludgeoning Injury. 
    * `2nd` pair: All in a straight AoE line, up to `20` Fields far, suffer `+1` [Bleeding](./strive-core.md#bleeding). 
    * `3rd` pair: All in a `100` Field radius around suffer `+1` Strain. 
    * `4th` pair: Up to `3` MST become [Berserked](./strive-core.md#berserk), if they fail a Self-Control Ob `2` Test. 
    * `5th` pair: All in a `10` Fields radius, suffer `1D8` Pure Damage. 
    * `6th` pair: All in a `10` Fields radius, suffer `-1` to every Attribute, for `3 Rounds.
    * `7th` pair: Reprieve. All in a `30` Fields radius, regain `+10` HP and regain `3` Stamina.
    * `8th` pair: All in a `100` Field radius around suffer `+2` Strain. 
    * `9th` pair: All in a `20` Field radius around suffer `5` Pure Damage.
    * `10th` pair: Up to `3` MST become [Pacified](./strive-core.md#berserk), if they fail a Self-Control Ob `3` Test. 
    * `11th` pair: All in a `20` Field radius around suffer `10` Pure Damage.
    * `12th` pair: All in a `100` Field radius around suffer `3D10 + 10` Pure Damage.
  * Level: `4`, AP: `4`, Innate

**Legendary Actions**:
* **Stop Time**:
  * Once a Round, at any time, stop time and move freely, up to `10` Fields far while no one else may act. Can be used to avoid Damage and other penalties. 
* **Silent Clap**:
  * Once a Round, a noiseless clap reverberates, shaking up the Arcanosphere, causing `+1` [Corruption](#corruption) in all magical creatures, in a `10` Field AoE radius around. 

#### Hollow Gazer
This major Demon is but a husk of a creature. Its decrepit form of a naked, deformed raven can barely stand upright. Yet its burning red gaze is unwavering and merciless. 

* **Power**: Elite, CR: `15`
* Summoning Ob: `4`, `4` Rounds, Requirements: [Murky Malevite Orb](#malevite) or greater
* **Roles**: Artillery, Shock-Trooper
  * This Demon is particularly deadly. It lacks utility, but makes up for that with its evil gaze, which can threaten foes even behind cover. 
  * Will summon Ravenlings to defend it, while it is the damage-dealer. 
  * It is immovable, meaning Force-Moving it around won't work. Its foes will have to come up with smarter solutions.
* **Behavior**: 
  * Like all Demons, it is bent on the destruction of everything around it. Its hate is pure and inconsolable. 
* **Tags**: Demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 1     | 5     | 1     | 6     | 3     | 8     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 3      | 0      | 60  | 12         |        | Half to all       |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Shambler](./strive-core.md#shambler-2-points--2-cr)
* [Immovable](./strive-core.md#immovable--2-points-2-cr);

**Assets**: None

**Skills**:
* **Deadly Gaze (Arc/Arc)**:
  * **Passive**: All victims it can see, in a `20` Field AoE line from it, begin to bleed incessantly from every orifice, suffering `6` Pure Damage every Turn. Its gaze pierces **all** - it is impossible to take cover from. 
  * Ranged, AoE, Innate
* **Oppressive Gaze (Arc/Arc)**:
  * Its maddening gaze is oppressive - its victims feel as though their head is being crushed and suffer `+1` [Strain](./strive-core.md#stamina--strain). This effect is constant and enduring.
  * AP: `2`, Ranged, AoE, Innate

**Legendary Actions**:
* **Ignore Damage**:
  * Once a Round, ignore an [Instance of Damage](./strive-core.md#damage--effects). 
* **Summon Ravenling**:
  * Once a Round, summon a [Ravenling](#ravenling) to fight for you. You can have at most `3` Ravenlings at the same time through use of this Ability. 

#### Preacher
This major Demon appears as little more than a horned skull attached by chains to a torso of stone. Dark wings and brightly glowing arcane symbols flank the torso, almost giving it a divine appearance. It seems harmless, but this is part of its devious scheme. 

* **Power**: Elite, CR: `15`
* Summoning Ob: `5`, `6` Rounds, Requirements: [Murky Malevite Orb](#malevite) or greater
* **Roles**: Commander, Disruptor
  * One can only endure so much fear and doubt before they break. The Preacher knows this and can look into the heads of its victims. It will drive them mad, drive them to destroy themselves and each other. 
  * This Demon is very hard to reach, as it can freely float wherever it wishes and is difficult to Force-Move.
* **Behavior**: 
  * This peculiar variant floats calmly, often placing itself amidst and above settlements, whence its sinister words are carried far by the Arcane winds. And yet, its victims view it as some sort of savior, come to bring them salvation from sin and death. 
* **Tags**: Demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 1     | 5     | 1     | 4     | 8     | 8     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 14     | 2      | 4      | 40  | 8          | 1      |                   |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Glider + Floater + Flyer](./strive-core.md#glider--2-points-2-cr)
* [Shambler](./strive-core.md#shambler-2-points--2-cr)

**Assets**: None

**Skills**:
* **Sinister Sermon (Wit/Arc)**:
  * **Sustained**: All in a `20` Field radius around it, who can hear it and whose Self-Control is `≤ 3` begin to doubt their life is just and right. They begin to think of the darkness as a soft embrace, and to long for it. Every victim becomes hostile towards any other creature that succeeded the check. 
  * Level: `6`, AP: `4`, Ranged, AoE, Innate
* **Prepare For Salvation (Wit/Arc)**:
  * A ST, up to `20` Fields away, becomes [Pacified](./strive-core.md#pacified) `+3`. 
  * Level: `6`, AP: `2`, Ob: `Opposed by Self-Control`, Ranged, AoE, Innate
* **Come To Me (Arc/Arc)**:
  * Cause all who have fallen victim to your Sinister Sermon to become [Pacified](./strive-core.md#pacified) and run toward you, seeking your *loving* embrace. 
  * AP: `1`, Innate
* **Embrace The Flock (Arc/Arc)**:
  * Draw the life from one of the victims to your Sinister Sermon or Come To Me, up to `20` Fields away. They suffer `10` Pure Damage and you heal for the same amount. 
  * AP: `2`, Innate

## Reptilian
Groups all non-draconic reptilian creatures. 

### Basilisk
The Basilisk is a large, four-legged, carnivorous reptilian, feared for its ability to paralyze its victims. Many tales tell of its petrifying gaze, though this is little more than superstition. In truth, it is the Basilisk's saliva that causes paralysis, a secret not widely known. They have tough, dark-brown or obsidian-colored scales. Their powerful bodies are well adapted to sudden bursts of movement, allowing them to emerge from hiding with surprising speed.

Basilisks are territorial ambush predators. They often lie in wait along well-traveled paths, burying themselves in loose sand, dirt or mud until only a small portion of their snout remains visible. Once suitable prey approaches, they burst forth and aggressively pursue their victims. Basilisks prefer non-rocky terrain, where sand, dirt and mud are plentiful, but have also been seen in marshes, where they employ similar ambush tactics while remaining submerged underwater.

Their primary weapon is a particularly potent saliva, which they spit at their prey with remarkable precision and at surprising distances. The substance immediately numbs the skin and gradually interferes with the victim's ability to control their muscles. Sufficient exposure eventually causes complete paralysis.

* **Power**: Elite, CR: `12`
* **Roles**: Ambusher, Disruptor, Brawler
  * A dangerous predator whose primary strength lies in gradually incapacitating its opponents.
  * Its saliva is particularly troublesome when allowed to affect the same victim repeatedly. Even a single successful hit can impair a PC's ability to respond effectively.
  * While its saliva is its preferred weapon, its powerful jaws make it a considerable threat in close combat.
* **Behavior**:
  * Territorial and aggressive. Will defend its hunting grounds against intruders.
  * Prefers to lie in wait, concealing itself beneath sand, loose earth or mud.
  * Often positions itself along well-traveled paths, waiting for unsuspecting prey.
  * Attempts to incapacitate a single victim with repeated applications of its saliva before closing in to bite.
  * Will aggressively pursue fleeing prey once it has revealed itself.
  * Prefers to remain close to its preferred hiding grounds and may retreat when severely threatened.
* **Tags**: Reptilian

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 5   | 5    | 7   | 6     | 2   | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 11 | 5      | 2      | 60 | 12      | 3D  | `6/3/0` Slashing <br> `5/3/0` Piercing <br> `4/2/0` Bludgeoning |

**Traits**:
* [Camouflage](./strive-core.md#camouflage--2-points-3-cr)

**Assets**: None

**Skills**:
* **Paralyzing Spit (Agi/Awar)**:
  * Spit a strand of highly potent saliva at a ST, up to `10` Fields away. The toxin progressively interferes with the victim's muscular control.
  * Each successful Attack applies `+1` Saliva Exposure to the victim. This effect is cumulative. `1` point of it can be shrugged off with a successful Toughness Test at Ob `3`. Saliva Exposure has the following stages:
    * `1` Exposure: The victim's AP regain is reduced by `1`.
    * `2` Exposure: The victim's movement is reduced to `2` Fields per AP spent. Sprinting still adds Sprinting Speed, but only half (RD).
    * `3` Exposure: The victim becomes [Stunned](./strive-core.md#stunned) for `1` Round.
  * Upon reaching `3` Exposure, all Saliva Exposure is removed. While Stunned, further applications of this Ability cannot build up additional Exposure.
  * Level: `5`, AP: `2`, Ob: `Opposed`, Ranged: `10`, ST, Innate
* **Bite (Agi/Str)**:
  * Bite down on a ST with your powerful jaws, tearing into flesh with your sharp teeth.
  * Level: `5`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `7` Piercing
  * `= 2`: `9` Piercing
  * `≥ 3`: `12` Piercing

### Centeel
Centeels are large, snake-like reptiles with countless pairs of small, clawed legs running along the length of their bodies. Each leg ends in a single, oversized claw, which the creature uses to cling to rough surfaces and to seize its prey. Their bodies are covered in a layer of tough, chitinous scales, providing considerable protection against physical harm.

Centeels are ambush predators, commonly found in underground caverns, abandoned structures, along rough cliffs and among the larger trees of dense forests. They are not particularly intelligent or agile, relying instead on patience, physical strength and their ability to approach prey from unexpected angles.

Their hunting strategy is unusual. Rather than attempting to kill their prey outright, a Centeel wraps part of its body around its victim and digs its many claws into their flesh. It then drags the helpless creature away, preferably to a secluded location where it can be subdued without interference. Centeels are particularly fond of dropping their prey into deep chasms, letting gravity do the work.

* **Power**: Regular, CR: `9`
* **Roles**: Ambusher, Disruptor
  * A specialized ambush predator that excels at isolating and abducting individual targets.
  * Its chitinous armor allows it to withstand the initial retaliation after an ambush, giving it time to retreat with its prey.
  * It is not particularly dangerous in a prolonged fight, but can become extremely dangerous when fighting near cliffs, chasms or other significant drops.
* **Behavior**:
  * Prefers to lie in wait on walls, ceilings, tree trunks or other elevated surfaces.
  * Targets isolated individuals, preferably those who have strayed away from their companions.
  * Attempts to Grapple a victim and immediately drag them away from the others.
  * Prefers to retreat towards elevated terrain or deep chasms, where it can drop its prey.
  * Avoids prolonged engagements and will retreat if it cannot secure a victim or escape with one.
* **Tags**: Reptilian

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 3   | 4    | 6   | 5     | 1   | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 8  | 4      | 2      | 50 | 12      | 2D  | `6/3/0` Slashing <br> `6/3/0` Piercing <br> `4/2/0` Bludgeoning |

**Traits**:
* [Armored](./strive-core.md#armored--3-points-4-cr)
* [Climber](./strive-core.md#climber--2-points-2-cr)

**Assets**: None

**Skills**:
* **Coiling Grapple (Str/Tough)**:
  * Wrap around a ST with your sinuous body, digging the numerous claws along your underside into its flesh. On a successful Attack, the target becomes [Grappled](./strive-core.md#grappled).
  * The Centeel can hold only one target at a time. While holding a target Grappled, it may drag them along as it moves. Its movement is reduced to `3` Fields per AP spent while dragging, including when climbing. It cannot Sprint while doing so.
  * A target may escape by winning an Opposed Unarmed Combat Test against the Centeel, as normal.
  * The Centeel may release a Grappled target for `1` AP. It often does this while positioned above a deep chasm or other significant drop. Resolve any resulting fall using [Gravity Hurts](./strive-core.md#gravity-hurts).
  * Level: `4`, AP: `2`, Ob: `Opposed by Unarmed Combat`, Melee, ST, Innate
  * `≤ 1`: `3` Piercing
  * `= 2`: `4` Piercing
  * `≥ 3`: `6` Piercing

## Swine-Beasts
Created in a vain and immoral conjuring of demons from another place, the Swine-Beasts themselves represent a cruel parody of man, molded from the flesh of pigs. All the worst properties of humanity are manifested in these unsavory creatures. 

A morphed and twisted union of human and swine flesh which stands on two legs, shorter than humans and in a perpetual hunch. They have boney claws instead of fingers and cloven swine-hooves instead of feet. Large tusks protrude aggressively from the jaw, as if reaching for victims. Red glowing, narrowed eyes glinting in the dark with malice. 

Beware the cesspits, the sewers, the bogs and marshes - any place where filth is abundant, for this is where the Swine thrive. They themselves are either impervious to the filth, or die too fast for it to matter, and will eat *anything*, with a particular appetite for flesh. They make it a particular point to bleed their victims, while skinning them alive and gloating at their pain. They are semi-demonic and live out the inherent cruelty that stems from that. 

They multiply quickly and often stay localized to their den. But they occasionally venture into more civilized areas to acquire food - which is often the inhabitants of those places - and plunder. They keep regular pigs as both livestock and as a means of reproducing, as when they have need of more of their foul kind, their shamans will perform the same wicked rituals to turn those harmless pigs into Swine-Beasts. 

### Swine Do Not Negotiate
Due to the demon bound inside them, they are inherently and irredeemably evil. Cruelty amuses them, injustice means nothing to them. They exist solely to mulitply, feed and destroy. Employ them for combat encounters. They do not negotiate and fight to the last. 

### Swine Tactics
The Swine's strength lies in their combat tactics. They work together, each precisely aware of their role, to stand united against a world that does not want them. 

Swine raiding parties usually comprise several [Stompers](#swine-stomper) and [Slashers](#swine-slasher) as the front-line, a few [Lungers](#swine-lunger) and several [Skewerers](#swine-skewerer) as support and back-line. If opposed by guardsmen or wannabe heroes, the Stompers and Slashers tie the enemy down and Lungers and Skewerers deal the real Damage. Very rarely, raiding parties may be joined by [Champions](#swine-champion) and [Ogres](#swine-ogre). 

Swine war parties are often headed by a [Champion](#swine-champion) and rarely by a [Shaman](#swine-shaman). Many [Stompers](#swine-stomper) and [Slashers](#swine-slasher) and even one or two [Ogres](#swine-ogre) act as the front-line. Many [Belchers](#swine-belcher) and several [Skewerers](#swine-skewerer) act as the back-line. Some [Lungers](#swine-lunger) try to flank and disrupt enemy formations. 

### Swine Hostility
The following [Hostility Actions](./strive-core.md#hostility) are available to all Swine.

#### Demonic Blood
**`-20` Hostility**: Suddenly, a Swine stops dead in its tracks, clawing at its skull and squealing in distorted pain, as demon horns spring from its forehead and the veins beneath its skin begin to glow in bright crimson. It grows to twice its size and peers around hungrily. 
* It gains `+30` Temporary HP.
* It becomes [Berserked](strive-core.md#berserk).
* Its Attacks deal an additional `+6` points of Slashing Damage. 

#### Filth & Darkness
**`-10` Hostility**: The foul Swine have prepared a trap! The battlefield is flooded with a nauseating miasma and covered in unnatural darkness! 
* All non-Swine with normal vision can only see up to `3` Fields far.
* All non-Swine suffer `-1D` to all Tests.

### Swine Belcher
This variant is small and stunted. Its legs are too short and deformed to be useful, so it stands on and walks with its hands, instead. But don't be fooled, this creature is not defenceless. Vile residue runs down its maw, hinting at its repugnant weaponry. 

* **Power**: Feeble, CR: `2`
* **Roles**: Sentry, Artillery
  * These disgusting little things are the sentries of the den. They are the ones who watch out for approaching enemies and will cause a terrible noise when they notice anything out of the ordinary, calling allies over to come take a look. 
  * By itself, this creature is a very low challenge. Employ it with allies nearby who it can alert, should the PCs fail to eliminate it quickly. 
* **Behavior**: 
  * Curious and investigative. 
  * Noisy - squeals and grunts to itself frequently. 
  * Underdog - avoids other Swine and tends to get pushed around by them. 
  * Dislikes bright light and can see well in the dark.
* **Tags**: Swine, demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 4     | 4     | 2     | 1     | 1     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 3      | 0      | 10  | 2          | 2      |                   |

**Traits**:
* [Disease-Ridden](strive-core.md#disease-ridden--1-point-1-cr)
* [Light-weight](strive-core.md#light-weight-2-points--2-cr)

**Assets**: Tattered Rags (Clothing)

**Skills**:
* **Observation**: Level: `3`
* **Bite (Agi/Str)**:
  * Chomp down on a ST. 
  * Level: `2`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `2` Piercing
  * `= 2`: `3` Piercing
  * `≥ 3`: `4` Piercing
* **Putrid Vomit (Agi/Awar)**:
  * Throw up a projectile of lumpy stomach acid and 'shoot' it at a target. 
  * Level: `4`, AP: `2`, Ob: `Opposed`, Ranged: `10`, ST, [Prefer Range](strive-core.md#general-weapon-traits), Innate
  * `≤ 1`: `4` Acid
  * `= 2`: `6` Acid
  * `≥ 3`: `8` Acid

### Swine Champion
This variant stands tall and proud, its wrinkled skin riddled with scars. Its tusks curl proudly, like a jaw-borne crest. 

* **Power**: Elite, CR: `7`
* **Roles**: Commander, Guardian
  * The strongest and toughest of the swine. A defender and conqueror. It has grit and wit at its disposal. Very rare and a very dangerous creature that will defend allies and inspire confidence in them. 
  * Employ this enemy to guard high value allies, like a shaman. 
* **Behavior**: 
  * Roams around whomever it is protecting, which is usually expected to be a shaman. 
  * Noisy - squeals and grunts to itself frequently. 
  * Usually the second in command, it demands respect from its lesser brethren, and will enforce its will if necessary. 
  * Dislikes bright light and can see well in the dark.
* **Tags**: Swine, demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 3     | 2     | 4     | 5     | 3     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 8      | 4      | 2      | 50  | 5          | 4      | `8/4/0` Slashing <br> `6/3/0` Piercing <br> `4/2/0` Bludgeoning |

**Traits**:
* [Hyperactive + Disruptive](strive-core.md#hyperactive--1-points-1-cr)

**Assets**: Polearm, Medium Shield, Swine Champion Armor

**Skills**:
* **Shield**: Level: `5`
* **Unarmed Combat**: Level: `3`
* **Weapon \<Polearm\>**: Level: `5`
* **Bite (Agi/Str)**:
  * Chomp down on a ST. 
  * Level: `3`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `2` Piercing
  * `= 2`: `3` Piercing
  * `≥ 3`: `4` Piercing
* **Gore (Str/Tough)**:
  * Slam into a ST with your massive tusks. 
  * AP: `4`, Ob: `Opposed`, Melee, ST
  * `≤ 1`: `Str + 2 (= 6)` Bludgeoning; Force-move `1`
  * `= 2`: `Str + 4 (= 8)` Bludgeoning; Force-move `2`
  * `≥ 3`: `Str + 6 (= 10)` Bludgeoning; Force-move `3`
* **Interrupt (Agi/Str)**:
  * **Reaction**: Upon an ally within `3` Fields of you being Attacked, jump in and take over the Defense Test, with `+1` [Edge](./strive-core.md#edge). 
  * AP: `2`, Ob: `Opposed`, ST, Innate
* **Swine Commanding (Tough/Wit)**:
  * A champion commands respect and obedience.
  * Level: `4`, Innate
  * **You Are Mine!**:
    * Instill fear and doubt into your a ST's heart, who becomes [Terrified](./strive-core.md#terrified) of you.
    * AP: `2`, Ob: `Opposed` by [Self-Control](./strive-core.md#self-control-toughtough), Ranged: `10`, Vocal
  * **Kill That One!**:
    * [Mark](./strive-core.md#marked) a ST of choice, up to `10` Fields away.
    * AP: `1`, Ob: `2`, Ranged, Vocal
  * **You Die When I Let You!**:
    * **Reaction**: Once in a battle, when an ally's HP are reduced to `0`, they are instead reduced to your `Hits * 3`. 
    * AP: `1`, Ranged, Vocal

**Hostility Actions**:
* [Collect Bounty](./strive-core.md#collect-bounty--4-points-3-cr)

### Swine Lunger
This variant is as almost as small as a Belcher, but with strong legs and arms, with atypically short tusks. Perhaps a youngling? It moves with uncanny precision, for a Swine. 

* **Power**: Regular, CR: `3`
* **Roles**: Ambusher, Disruptor, Shock-Trooper
  * A reckless fighter who will happily leap into a group of enemies and begin causing chaos amidst their ranks. 
  * Employ as a disruptor of tight formations. 
* **Behavior**: 
  * Tends to stick to the shadows, from which to jump enemies. 
  * Noisy - squeals and grunts to itself frequently. 
  * Dislikes bright light and can see well in the dark.
* **Tags**: Swine, demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 6     | 2     | 3     | 2     | 2     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 10     | 4      | 0      | 20  | 2          | 3      |                   |

**Traits**: None

**Assets**: Tattered Rags (Clothing), Dagger x2

**Skills**:
* **Stealth**: Level: `4`
* **Weapon \<Dagger\>**: Level: `5`
* **Lunge (Agi/Agi)**:
  * Lunge up to `7` Fields far, dealing Damage to all foes in your path with your weapons. Does not provoke [Opportunity Attacks](strive-core.md#opportunity-Attacks). 
  * Level: `4`, AP: `3`, Ob: `3`, Melee, AoE (line), Innate
  * `≤ 1`: `2` Slashing
  * `= 2`: `4` Slashing
  * `≥ 3`: `6` Slashing
* **Vault & Jab (Agi/Agi)**:
  * Jump over an adjacent enemy, landing behind them, and Attack them. Does not provoke [Opportunity Attacks](strive-core.md#opportunity-Attacks). 
  * Level: `5`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `Agi - 2 (= 4)` Slashing; Force-move `1`
  * `= 2`: `Agi (= 6)` Slashing; Force-move `2`
  * `≥ 3`: `Agi + 2 (= 8)` Slashing; Force-move `3`

### Swine Ogre
A hulking mass of Swine and muscle, towering above its lesser brethren. Despite its imposing nature, it frequently looks to the other Swine for guidance. Outside moments of violence, it appears lethargic. 

* **Power**: Regular, CR: `5`
* **Roles**: Disruptor, Tank
  * Too dumb to realize any peril it might be in, it will happily stride straight into the middle of an enemy formation and is quite capable of staying there for a while. 
  * Employ as a distraction - a meat shield to draw the fire of enemies. 
* **Behavior**: 
  * Tends to sit around lazily, almost absent-mindedly. A dullard only excited by the prospects of violence. 
  * Noisy - squeals and grunts to itself frequently. 
  * Dislikes bright light and can see well in the dark.
* **Tags**: Swine, demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 1     | 1     | 8     | 6     | 1     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 3      | 4      | 4      | 60  | 7          | 1      |                   |

**Traits**: None

**Assets**: Tattered Rags (Clothing), Crusher

**Skills**:
* **Weapon \<Crusher\>**: Level: `2`
* **Slam (Str/Tough)**:
  * Slam into a ST.
  * Level: `4`, AP: `2`, Ob: `Opposed`, Melee, ST, `Strength` Bludgeoning Damage, Innate
  * `≤ 1`: `Strength - 2 (= 6)` Bludgeoning; Force-move `1`
  * `= 2`: `Strength (= 8)` Bludgeoning; Force-move `2`
  * `≥ 3`: `Strength + 2 (= 10)` Bludgeoning; Force-move `3`
* **Tusk Thrust (Agi/Str)**:
  * Slam into a ST with your enormous tusks, imapling your victim upon them. 
  * Level: `3`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `2` Piercing; Force-move `1`
  * `= 2`: `4` Piercing; Force-move `2`
  * `≥ 3`: `6` Piercing; Force-move `3`

### Swine Shaman
An intelligent and cruel leader among the Swine. Its gaze attentively surveys all, as it stands proudly, in relatively clean clothes and at the center of Swine society. The bright crimson in its surface-level veins glows faintly. Elaborate arrangements of bones sewn to its clothes lend it an air of dark majesty. 

* **Power**: Regular, CR: `7`
* **Roles**: Commander, Supporter
  * It hangs back and lets its lesser brethren do the dirty work for it. But it will also ensure they succeed, as you cannot trust those buffoons with anything on their own.
  * Employ as a boss encounter, coupled with several other Swine, most notably at least one Swine Champion. 
* **Behavior**: 
  * Can usually be found in its den, scheming and plotting, mistreating 'life-stock' and making clothes from 'people-skin'. Or, found leading raids on the territories of 'civilized' folk. 
  * Noisy - squeals and grunts to itself frequently. 
  * Dislikes bright light and can see well in the dark.
* **Tags**: Swine, demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 2     | 3     | 4     | 5     | 6     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 3      | 0      | 40  | 4          | 2      |                   |

**Traits**: None

**Assets**: Fine Rags (Clothing)

**Skills**:
* **Magic School \<Hexing\>**: Level: `5`
* **Medicine**: Level: `3`
* **Bite (Str/Tough)**:
  * Chomp down on a ST. 
  * Level `2`, AP: `2`, Ob: `Opposed`, ST, Melee, Innate
  * `≤ 1`: `2` Piercing
  * `= 2`: `3` Piercing
  * `≥ 3`: `4` Piercing
* **A Leader Of Swine (Wit/Wit)**:
  * A shaman commands respect and terror.
  * Level: `5`, Innate
  * **Fire Up The Blood**:
    * Strike up a haunting chant, in demonic language, stirring the blood of your fellow Swine. One of of them, up to `15` Fields away is enraged, as their demonic blood begins to boil and leak out of their eyes and nostrils. Until the end of Combat, every tick, this enraged Swine suffers `3` points of Pure Damage, but also deals an additional `8` points of Bludgeoning Damage on every successful Attack. 
    * AP: `3`, Ob: `2`, ST (ally Swine), Ranged: `15`, Vocal
  * **Drums Of Terror**:
    * Beating on a drum with a human face stretched across it, instill terror in your foes. Every non-Swine in a `15` Field AoE radius around must succeed a Self-Control Test with Ob equal to the Shaman's `Hits + 1`, or else become [Terrified](strive-core.md#terrified) of the shaman. 
    * AP: `2`, Ob: `Opposed by Self-Control + 1`, MST, Ranged: `15`, Auditory
  * **You Die When I Let You!**:
    * **Reaction**: Once in a battle, when an ally's HP are reduced to `0`, they are instead reduced to your `Hits * 3`. 
    * AP: `1`, Ranged, Vocal

### Swine Skewerer
This variant has full dark-red fur and much shorter tusks. It moves deftly, albeit sloppily. 

* **Power**: Regular, CR: `5`
* **Roles**: Artillery, Trapper
  * A hunter and trapper, it tends to prefer indirect confrontation. 
  * Employ as a back-liner and ambusher, who will prepare the battlefield with dangerous traps ahead of time. 
* **Behavior**: 
  * Usually looking for and stalking prey, until finally striking from concealment. 
  * Dislikes bright light and can see well in the dark.
* **Tags**: Swine, demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 5     | 3     | 4     | 3     | 2     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 10     | 4      | 0      | 30  | 4          | 2      |                   |

**Traits**:
* [Poisoner](strive-core.md#poisoner--2-points-2-cr)

**Assets**: Tattered Rags (Clothing), Javelin x8, Trap: Bear x3

**Skills**:
* **Observation**: Level: `3`
* **Stealth**: Level: `5`
* **Throw Javelin (Agi/Str)**:
  * Throw a javelin at a ST. 
  * Level: `4`, Ob: `Opposed`, Ranged: `10`, ST, Innate
  * `≤ 1`: `4` Piercing
  * `= 2`: `6` Piercing
  * `≥ 3`: `8` Piercing

### Swine Slasher
This variant is lanky, lacking much of the bulk of its brethren. 

* **Power**: Regular, CR: `4`
* **Roles**: Brawler, Shock-Trooper
  * Employ as a front line fighter and cannon-fodder. Not meant to be particularly challenging, but rather as a wall of flesh in the way of high value targets. 
* **Behavior**: 
  * Noisy - squeals and grunts to itself frequently. 
  * Dislikes bright light and can see well in the dark.
* **Tags**: Swine, demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 2     | 4     | 3     | 1     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 5      | 3      | 1      | 30  | 4          | 2      |                   |

**Traits**: None

**Assets**: Tattered Rags (Clothing), Axe, Light Shield

**Skills**:
* **Shield**: Level: `3`
* **Weapon \<Axe\>**: Level: `3`

### Swine Stomper
This variant is massive and strong. Most of its body is covered in dark, dirty clumped up fur. The tusks are menacing weapons of their own. 

* **Power**: Regular, CR: `5`
* **Roles**: Brawler, Disruptor
  * These hulking beasts represent the swine-folks front line fighters. They protect the squalid den and impede intruders who threaten the shaman. 
  * Employ as a front line fighter. May be taken down quickly, as it will not dodge, so consider using more than one in a fight. Intended to be a wall of flesh in the way toward high value targets. 
* **Behavior**: 
  * Very aggressively pushes enemies around. 
  * Bullies other Swine who aren't champions or shamans. 
  * Noisy - squeals and grunts to itself frequently. 
  * Dislikes bright light and can see well in the dark.
* **Tags**: Swine, demon

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 1     | 6     | 4     | 1     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 4      | 3      | 3      | 40  | 4          | 1      |                   |

**Traits**: None

**Assets**:
* Clothing: Swine Armored Rags, Crusher

Swine Armored Rags: Slashing `6`, Piercing `4`, Bludgeoning `3`, Acid `6`

**Skills**:
* **Unarmed Combat**: Level: `4`
* **Weapon \<Crusher\>**: Level: `3`
* **Bite (Agi/Str)**:
  * Chomp down on a ST. 
  * Level: `3`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `2` Piercing
  * `= 2`: `3` Piercing
  * `≥ 3`: `4` Piercing
* **Gore (Str/Tough)**:
  * Slam into a ST with your massive tusks. 
  * Level: `3`, AP: `2`, Ob: `Opposed`, Melee, ST
  * `≤ 1`: `Str (= 6)` Bludgeoning; Force-move `1`
  * `= 2`: `Str + 2 (= 8)` Bludgeoning; Force-move `2`
  * `≥ 3`: `Str + 4 (= 10)` Bludgeoning; Force-move `3`

## Terronid Swarm
The Terronid Swarm is a hive-mind of territorial insects, headed by a Terronid Queen. Hives tend to grow deep underground, sometimes even right below a city, but by no means too far to cause trouble. Their tunnels will break surface in multiple locations, whence they stage regular raids from. 

### Terronid Elder
Terronid Elders are rare psionic specialists whose minds are deeply attuned to the Terronid brood. They are physically unimpressive and possess no direct means of attacking their foes. Instead, they channel their psychic abilities into a single Terronid, greatly enhancing its combat capabilities.

The death of an Elder causes a violent psychic backlash throughout the brood. Nearby Terronids are overwhelmed by the sudden disruption of their shared consciousness, leaving them momentarily incapacitated.

* **Power**: Regular, CR: `5`
* **Roles**: Commander, Supporter
  * Empowers a single Terronid, usually the most dangerous member of the brood.
  * Remains behind other Terronids to avoid direct confrontation and maintain its concentration.
  * Its death causes a psychic shock that incapacitates nearby Terronids.
* **Behavior**:
  * Elders are cautious and rarely approach their enemies. They remain close enough to their brood to support its strongest members.
  * They prioritize maintaining their psychic connection over defending themselves.
* **Tags**: Terronid, arthropod, psychic

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 2   | 3    | 2   | 3     | 5   | 8   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor  |
| -- | ------ | ------ | -- | ------- | --- | ------ |
| 10 | 2      | 0      | 30 | 6       | 1D  |        |

**Traits**:
* **Psionic Collapse**: Upon dying, all other Terronids within an AoE `10` radius become **Stunned** for `2` Rounds. This duration overrides the Condition's normal Automatic Shrug-Off at the end of the Turn.

**Assets**: None

**Skills**:
* **Brood Empowerment (Arc/Wit)**:
  * **Concentration (2)**: An allied Terronid gains `+2` Damage on all Attacks, `+2` Fields to Forced Movement caused by its Attacks, and `+2` Damage Resistance against all Damage types except Pure. 
  * **Level**: `5`, AP: `2`, Ob: `2`, Ranged: `20`, ST, Innate

### Terronid Floater
Terronid Floaters are unusual insectoids whose bodies consist almost entirely of a large, gas-filled sac. The highly combustible gas within provides buoyancy, allowing them to hover above the ground and drift through the air. Their sack is covered in countless small, hardened spikes, which they can detach and launch at considerable speed.

Floaters are specialized ranged combatants. They typically maintain their distance from intruders, peppering them with volleys of their sharp projectiles while remaining out of reach of melee fighters. Their ability to hover gives them access to elevated positions from which they can attack with relative safety.

However, their peculiar physiology comes with a considerable weakness. The gas within their bodies is highly combustible, making them exceptionally vulnerable to fire. When a Floater dies, its gas sac often ignites and bursts violently, releasing a wave of burning gas.

* **Power**: Regular, CR: `7`
* **Roles**: Artillery
  * A dedicated ranged combatant that attacks from a distance using its detachable spikes.
  * Its ability to hover allows it to attack from elevated positions and makes it difficult for melee combatants to reach.
  * Its gas sac is highly combustible, making Burning Damage particularly dangerous. When killed, it may explode and harm nearby creatures.
* **Behavior**:
  * Prefers to remain airborne and maintain distance from its opponents.
  * Uses elevated positions to gain advantageous firing angles.
  * Launches repeated volleys of spikes at approaching enemies.
  * Attempts to retreat when enemies get too close.
  * Does not willingly engage in melee combat.
  * Its explosive death can be dangerous to nearby Terronids as well as intruders.
* **Tags**: Terronid, arthropod

| Agi | Awar | Str | Tough | Wit   | Arc |
| --- | ---- | --- | ----- | ----- | --- |
| 4   | 4    | 2   | 2     | 1     | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 9  | 3      | 0      | 20 | 4       | 1D  |       |

**Traits**:
* [Glider + Floater](./strive-core.md#glider--1-point-1-cr)
* [Death Rattle](./strive-core.md#death-rattle--2-points-3-cr) (Explode: `2D4` Burning to all adjacent creatures)
  * This Death Rattle only triggers through Burning or Electrical Damage. 
* [Vulnerable](./strive-core.md#vulnerable-2-points--2-cr) (Burning)

**Assets**: None

**Skills**:
* **Spine Volley (Agi/Awar)**:
  * Detach and launch a volley of hardened spikes at a ST, up to `10` Fields away.
  * Level: `4`, AP: `2`, Ob: `Opposed`, Ranged: `10`, Range Only, ST, Innate
  * `≤ 1`: `4` Piercing
  * `= 2`: `6` Piercing
  * `≥ 3`: `9` Piercing

### Terronid Queen
The Terronid Queen is the central figure of a Terronid swarm. Larger and more imposing than the other members of her kind, she possesses formidable psionic abilities that allow her to influence and coordinate the creatures under her command.

Her mind is closely connected to those of her Terronids, allowing her to communicate with them over considerable distances without uttering a sound. She can also extend this connection to other creatures, establishing direct mental communication regardless of language.

More importantly, the Queen can channel her psionic power into individual members of her swarm, temporarily enhancing their physical capabilities. Those empowered become considerably more dangerous, striking with greater force and resisting attacks that would otherwise incapacitate them.

Although capable of attacking the minds of her enemies directly, the Queen generally avoids physical confrontation. Her only conventional weapon is a corrosive secretion that she can spit over a wide area, punishing anyone who approaches too closely.

* **Power**: Elite, CR: `9`
* **Roles**: Commander, Supporter
  * A powerful support creature that strengthens other Terronids and coordinates their actions.
  * Her presence makes an entire swarm more dangerous, particularly when she empowers a strong individual such as a Terronid Warrior.
  * While capable of attacking directly, she prefers to remain protected by her swarm.
* **Behavior**:
  * Remains close to the center of her swarm, usually surrounded by Warriors and Workers.
  * Uses telepathy to coordinate the actions of her Terronids and direct them towards intruders.
  * Empowers the most dangerous available minion, preferably a Warrior engaged in close combat.
  * Uses her psychic assault against particularly dangerous opponents or those attempting to reach her.
  * Uses her acid spit when several enemies approach her or threaten her immediate surroundings.
  * Will attempt to escape if her swarm is defeated and she is left exposed.
* **Tags**: Terronid, arthropod, psychic

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 3   | 5    | 4   | 6     | 5   | 8   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 13 | 4      | 2      | 60 | 12      | 3D  |       |

**Traits**: None

**Assets**: None

**Skills**:
* **Psionics (Arc/Wit)**:
  * **Brood Empowerment**:
    * Establish a powerful psionic connection with a single Terronid minion, strengthening its physical capabilities.
    * The target gains `+2` Damage on all its Attacks, increases the distance of any Forced Movement it causes by `+2` Fields and gains `+2` Damage Resistance against all Damage types except Pure.
    * Only one minion may be empowered at a time. The effect ends when the Queen breaks Concentration or the target leaves her range.
    * Level: `5`, AP: `2`, Ob: `2`, Ranged: `20`, ST, Innate, Concentration (2)
  * **Telepathic Communication**:
    * Communicate mentally with any number of creatures within an AoE `20` radius around you. Communication is two-way, and language barriers do not apply.
    * The Queen may selectively address individual creatures or broadcast a message to everyone within range.
    * Passive, Innate
  * **Psychic Assault**:
    * Assault the mind of a single creature, inflicting severe psychic pain.
    * Level: `4`, AP: `2`, Ob: `Opposed by Self-Control`, Ranged: `20`, ST, Innate
    * `≤ 1`: `4` Psychic
    * `= 2`: `6` Psychic
    * `≥ 3`: `8` Psychic
* **Acid Spit (Agi/Tough)**:
  * Expel a glob of highly corrosive acid over a wide area in front of you.
  * Level: `4`, AP: `3`, Ob: `3`, AoE `3` cone, Ranged, Innate
  * `≤ 1`: `4` Acid
  * `= 2`: `6` Acid
  * `≥ 3`: `8` Acid

### Terronid Sentinel
Terronid Sentinels are small, comparatively frail insectoids specialized for reconnaissance and early warning. Their lightweight bodies are equipped with a pair of wings, allowing them to make short flights between elevated vantage points. Their prominent antennae are particularly sensitive to movement and vibrations, making them well suited to detecting approaching intruders.

Although not particularly dangerous in combat, Sentinels possess glands that allow them to spit small quantities of highly corrosive acid at potential threats. This is primarily a defensive measure, intended to discourage pursuers long enough for the Sentinel to escape.

Their most important function, however, is to alert other Terronids to the presence of intruders. Upon detecting a threat, a Sentinel emits a distinctive, piercing call that can be recognized by others of its kind. This signal can alert an entire swarm and cause nearby Terronids to converge on the intruders.

* **Power**: Feeble, CR: `7`
* **Roles**: Sentry, Supporter
  * A reconnaissance creature that serves as an early warning system for its swarm.
  * Not particularly dangerous on its own, but can turn an otherwise manageable encounter into a much larger threat by alerting nearby Terronids.
  * Its ability to fly short distances allows it to reach elevated vantage points and escape ground-bound pursuers.
* **Behavior**:
  * Prefers to remain at elevated vantage points, surveying its surroundings.
  * Actively investigates unfamiliar movements and disturbances.
  * Attempts to avoid combat, using its flight to escape when threatened.
  * When detecting intruders, immediately emits an alarm call to alert other Terronids.
  * Uses its acid spit only when cornered or pursued.
* **Tags**: Terronid, arthropod

| Agi | Awar | Str | Tough | Wit   | Arc |
| --- | ---- | --- | ----- | ----- | --- |
| 3   | 5    | 1   | 1     | 2     | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 10 | 2      | 0      | 10 | 2       | 2D  |       |

**Traits**:
* **Short Flight**: The Sentinel can fly at its normal movement speed of `4` Fields per AP spent. It can spend at most `2` AP per Turn flying and must end its Turn on a surface. It cannot Sprint while flying.

**Assets**: None

**Skills**:
* **Acid Spit (Agi/Awar)**:
  * Spit a small glob of corrosive acid at a ST, up to `6` Fields away.
  * Level: `3`, AP: `2`, Ob: `Opposed`, Ranged: `6`, ST, Innate
  * `≤ 1`: `2` Acid
  * `= 2`: `3` Acid
  * `≥ 3`: `4` Acid
* **Alarm Call (Awar/Wit)**:
  * Emit a piercing, characteristic call to alert other Terronids to the presence of intruders.
  * All Terronids within `20` Fields who can hear the call are alerted. They know the general direction of the intruders and that their territory has been breached. The GM determines how quickly they can respond, based on their distance and circumstances.
  * Can be used once per encounter.
  * Level: `1`, AP: `1`, Innate

### Terronid Warrior
A Terronid Warrior is a fearsome insectoid combatant, characterized by its imposing stature and two enormous, pointed forelimbs. These appendages are powerful weapons, capable of smashing opponents aside or piercing through even substantial armor. The Warrior can also use them to seize and pin down a single victim, holding them in place with tremendous force.

Terronid Warriors are naturally suited to front-line combat. Their sturdy exoskeleton provides substantial protection, allowing them to withstand considerable punishment while engaging their enemies at close range. They are particularly dangerous when supported by other members of their swarm, as they can keep individual opponents occupied while their allies close in.

* **Power**: Elite, CR: `12`
* **Roles**: Brawler, Disruptor, Tank
  * A formidable front-liner capable of dealing considerable Damage and disrupting enemy formations.
  * Its two forelimbs provide different tactical options: it can push enemies away, puncture them with devastating attacks or pin one opponent down.
  * While its exoskeleton provides good protection, its reliance on its forelimbs means that grappling an opponent significantly limits its offensive capabilities.
* **Behavior**:
  * Aggressively advances towards the enemy front line.
  * Uses its Slam attack to push opponents away from vulnerable allies or disrupt enemy formations.
  * Prefers its Impale attack against particularly dangerous or vulnerable opponents.
  * May seize an opponent with both forelimbs, pinning them in place while its swarm attacks the remaining enemies.
  * Rarely retreats while other members of its swarm remain engaged in combat.
* **Tags**: Terronid, arthropod

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 5   | 4    | 8   | 8     | 1   | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 10 | 6      | 3      | 80 | 16      | 3D  | `8/4/0` Slashing <br> `6/3/0` Piercing <br> `4/2/0` Bludgeoning |

**Traits**:
* [Armored](./strive-core.md#armored--3-points-4-cr)

**Assets**: None

**Skills**:
* **Slam (Str/Tough)**:
  * Bring both forelimbs down upon your opponent, striking with tremendous force and sending them flying backwards.
  * Level: `5`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `6` Bludgeoning; Force-move `2`
  * `= 2`: `8` Bludgeoning; Force-move `3`
  * `≥ 3`: `10` Bludgeoning; Force-move `4`
* **Impale (Str/Tough)**:
  * Drive a pointed forelimb into your opponent, attempting to pierce through their defenses.
  * Level: `5`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `8` Piercing
  * `= 2`: `10` Piercing
  * `≥ 3`: `13` Piercing
* **Forelimb Grapple (Str/Tough)**:
  * Seize a single opponent with both forelimbs, wrapping around the victim and holding them firmly in place. The target becomes [Grappled](./strive-core.md#grappled).
  * While maintaining this Grapple, both forelimbs are occupied. The Terronid Warrior cannot use Slam or Impale or initiate another Forelimb Grapple until it releases its victim or the victim escapes.
  * The Terronid Warrior may release its victim at the cost of `1` AP. A Grappled victim may escape by winning an Opposed Unarmed Combat Test against the Warrior, as normal.
  * Level: `5`, AP: `2`, Ob: `Opposed by Unarmed Combat`, Melee, ST, Innate

### Terronid Worker
Terronid Workers are the most common members of a Terronid swarm. Although considerably less imposing than their Warrior counterparts, they are still dangerous when encountered in sufficient numbers.

Workers are primarily responsible for maintaining the swarm's tunnels, gathering resources and tending to its young. They are not particularly strong or resilient, and possess no specialized means of attacking their enemies. When threatened, however, they will readily swarm intruders and bite at them with their mandibles.

* **Power**: Feeble, CR: `4`
* **Roles**: Brawler
  * A weak melee combatant that relies on numbers to overwhelm its opponents.
  * Individually poses little threat, but a large group can quickly become troublesome.
* **Behavior**:
  * Usually found in groups, carrying out various tasks for the swarm.
  * Will aggressively defend themselves and nearby members of their swarm.
  * Attempts to overwhelm isolated opponents through sheer numbers.
  * Rarely fights to the death and may scatter when its situation becomes desperate.
* **Tags**: Terronid, arthropod

| Agi | Awar | Str | Tough | Wit | Arc |
| --- | ---- | --- | ----- | --- | --- |
| 3   | 2    | 3   | 1     | 1   | 0   |

| BI | Sprint | Stabil | HP | Stamina | Def | Armor |
| -- | ------ | ------ | -- | ------- | --- | ----- |
| 6  | 2      | 0      | 10 | 2       | 1D  |       |

**Traits**: None

**Assets**: None

**Skills**:
* **Bite (Agi/Str)**:
  * Snap your mandibles shut around an adjacent ST.
  * Level: `2`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `2` Piercing
  * `= 2`: `3` Piercing
  * `≥ 3`: `4` Piercing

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

## Undead
Whether they occur naturally or unnaturally, both your typical undead and some more unusual specimen may haunt your world. While the Fantasy Module assumes them to be mindless monsters, you may of course decide for your world that they may in fact retain some if not all of their sapience. This Module assumes sapient Undead to be **Liches**, a greater form of [Revenant](#revenant), which you may build as you would any proper NPC. 

### Undead Hostility
The following [Hostility Actions](./strive-core.md#hostility) are available to most Undead.

#### Rise Again
**-10 Hostility**: Undead just don't stay down. One of them rises again, rejoined with whatever body parts it may have lost along the way by ghostly tendrils. 
* The Undead gains `+20` Temporary HP.

### Alp
The Alp is a predator, yet it preys not on flesh, but on raw fear itself. For this reason, it often encroaches on civilization, where it causes streaks of never ending nightmares for the people. They can take this evil spiel so far as to drive their victims insane. Suicides in villages haunted by Alps are not uncommon.

This hunched humanoid is pale and haggard. Its face is featureless, devoid of eyes and mouth. Long claws at the ends of its three fingers clarify its hostile intent. 

Alps are a fairly common occurence throughout the world. How they reproduce is a bit of a mystery, though it is assumed to be related victims taking their own lives. In a way, the Alp's condition might be carried like a self-perpetuating curse. Fact is that the graves of suicides often end up empty just a few days later. Although such graves are often regarded as sacrilegious and are ill-favored by the locals, which may simply have decided they have a better use for the space or valuables the victim was buried with. 

* **Power**: Elite, CR: `14`
* **Roles**: Ambusher
  * Employ as an investigation and moderate combat challenge. 
  * If you want to ramp up the challenge, have the encounter begin near a civilian victim which the Alp is about to or already has put to sleep, so it can immediately use "Induce Nightmare". 
  * Will try to Induce Sleep as often as it can and then Induce Nightmare. 
  * Will Rend singular nearby foes if given the chance. Tries to avoid being surrounded. 
  * Has a sense of self preservation and will try to flee Combat when things go awry. 
* **Behavior**: 
  * Stays close to civilization. May sometimes even hide inside towns and cities. 
  * Only active at night. Tends to hibernate during the day, in a well hidden location. 
* **Tags**: Undead, psychic

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 4     | 2     | 2     | 3     | 5     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 11     | 4      | 0      | 30  | 6          | 3      |                   |

**Traits**:
* [Camouflage](./strive-core.md#camouflage--2-points-3-cr)

**Assets**: Usually none, although it may still wear whatever jewelry it had in life.

**Skills**: 
* **Stealth**: Level `3`
* **Induce Nightmare (Wit/Arc)**:
  * Induces nightmares on all nearby (`20` Field AoE radius around the Alp) sleeping Characters. This strengthens the Alp, removing `1` active Injury for every induced nightmare. The Alp gains `+3` to Strength and `+1` to Toughness. While nightmare lasts, every Turn the Alp regains `5` HP for every nightmare and every victim suffers `5` Psychic Damage. Nightmare lasts for `5` Rounds or `30` minutes. Any creature with a nightmare can be woken up (in any way you like), at Ob `3`. The Alp immediately loses boons for every Character woken up early. This ability does not stack with itself. After the time is up, the affected creatures automatically wake up. 
  * Does not stack: Every sleeping Character can only be affected once. 
  * Level: `7`, AP: `2`
* **Induce Sleep (Wit/Arc)**:
  * Forces the victim to fall asleep, on the spot. They become [Unconscious](./strive-core.md#unconscious), but can be woken through physical harm or a very strong shaking, at Ob `3` for Tests to wake them up. 
  * Level: `7`, AP: `2`, Ob: `Opposed by Self-Control`, ST, Ranged: `20`, Psionic
* **Rend (Agi/Str)**:
  * Tear a victim to shreds. 
  * Level: `3`, AP: `2`, Ob: `Opposed`, ST, Melee
  * `≤ 1`: `Str + 2 (= 4)` Slashing
  * `= 2`: `Str + 4 (= 6)` Slashing
  * `≥ 3`: `Str + 6 (= 8)` Slashing

### Bloated Shambler
Bloated shamblers are grotesque, hulking masses of bloated undead flesh. They're a type of flesh golem, comprised of multiple bodies sewn together and filled with noxious, rotten air. With a vacant gaze through dulled eyes they waddle towards their goal, struggling to stay on their swollen feet, yet unfaltering in their sinister purpose. 

* **Power**: Regular, CR: `4`
* **Roles**: Disruptor, Tank
  * Employ as a priority target, that will punish foes who neglect it. It tries to get as close to as many enemies as possible and then attempts to grapple and choke the life out of whoever is most accessible. 
  * If left alive for too long, it will explode in a gory and nauseating display, that will Force-Move foes and deal Damage to them.
  * Will attempt to grapple and then Choke a foe. 
* **Behavior**: 
  * When [bound](#soul-binding-arctough), will only follow its master's commands. Otherwise, wanders aimlessly or stands still, staring into space. But may become hostile if agitated. 
* **Tags**: Undead

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 1     | 1     | 5     | 5     | 1     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 3      | 3      | 3      | 50  | 10         | 1      | `-5` Slashing     |

**Traits**:
* [Death Rattle](./strive-core.md#death-rattle--2-points-3-cr) (Explode: `2D4` Bludgeoning and Force-Moving `5` Fields, in an AoE radius of `2` Fields)
* [Shambler](./strive-core.md#shambler-2-points--2-cr)
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)

**Assets**: None

**Skills**: 
* **Grapple (Str/Str)**: 
  * Wrap your swollen hands around a ST's neck, Grappling them. 
  * Level `5`, AP: `2`, Melee, ST, Innate
* **Choke (Str/Tough)**:
  * If grappling a ST, choke the life out of them. 
  * Level `3`, AP: `1`, Melee, ST, Innate
  * `≤ 1`: `4` Bludgeoning
  * `= 2`: `6` Bludgeoning
  * `≥ 3`: `8` Bludgeoning

### Bone Spider
Bone spiders are a particularly nasty type of undead, often employed by necromancers as guardians or scouts. 

As their name implies, bone spiders are an amalgamation of various different bones that come together to form the shape of a spider.

Three skulls sit on its blobby body's front and two large fangs protrude from the larger central skull's jaw.

Eight very long and thin bony legs carry the creature's weight. Their ends are sharpened, with little "hooks" of bone protruding from the side, which allows the bone spider to stick to any surface.

* **Power**: Regular, CR: `10`
* **Roles**: Ambusher, Shock-Trooper
  * Employ 
* **Behavior**: 
  * When [bound](#soul-binding-arctough), will only follow its master's commands. Otherwise, wanders aimlessly or stands still, staring into space. But may become hostile if agitated. 
* **Tags**: Undead, construct

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 5     | 1     | 5     | 5     | 1     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 3      | 3      | 3      | 50  | 10         | 3D     | `6/3/0` Slashing <br> `8/4/0` Piercing <br> `-5` Bludgeoning <br> Poison immune |

**Traits**:
* [Death Rattle](./strive-core.md#death-rattle--2-points-3-cr) (Explode: `2D4` Bludgeoning and Force-Moving `5` Fields, in an AoE radius of `2` Fields)
* [Shambler](./strive-core.md#shambler-2-points--2-cr)
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)

**Assets**: None

**Skills**: 
* **Rend (Agi/str)**:
  * Strike at a ST with your claws, rending their flesh. 
  * Level `3`, AP: `1`, Melee, ST, Innate
  * `≤ 1`: `5` Slashing
  * `= 2`: `7` Slashing
  * `≥ 3`: `10` Slashing

### Ghoul
A lesser Undead that stalks graveyards and fresh battlefields, in search of carrion. 

They're generally seen as nuisances that defile places of supposed eternal rest. When alone, they're not particularly threatening, but can prove quite dangerous in larger numbers. Ghouls are also fiercely territorial, driven by pure instinct to Attack any intruders. The only exception to this rule is observable near feasting grounds, where food is very abundant. Otherwise, they're nomadic creatures, moving on whenever a feeding ground has been exhausted. Sometimes they move in packs, but most commonly, they migrate alone. 

They're squat creatures, with spotted pale skin. Their pathetic stature belies the threat they represent. Their long, gorilla-like arms are lined with bony spikes, which can cause nasty wounds. Their deformed hands end in long claws of bone, while their large split jaw can easily crush bone. 

* **Power**: Regular, CR: `8`
* **Roles**: Brawler
  * While not particularly threatening on their own, they become deadly en masse, as they can heal themselves. 
  * Will use Rend whenever at `10+` HP, otherwise attempts to Bite, in order to heal. 
* **Behavior**: 
  * When [bound](#soul-binding-arctough), will only follow its master's commands. Otherwise, stalks battlefields and graveyards, or any other place of death. 
  * Their bite and their excrements can pass on their condition, which only manifests a long time after death. As such, there is always a steady influx of Ghouls, as it is impossible to tell where they've been and near impossible to detect the latent curse. 
  * Too stupid to flee Combat when things go awry. 
* **Tags**: Undead

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 5     | 2     | 5     | 2     | 2     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 3      | 0      | 20  | 4          | 2      |                   |

**Traits**:
* [Fast](./strive-core.md#fast--2-points-2-cr)
* [Disease-Ridden](./strive-core.md#disease-ridden--1-point-1-cr)

**Assets**: None

**Skills**: 
* **Bite (Str/Tough)**:
  * Bite an adjacent ST with your huge split jaw and feast! 
  * Level `3`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `2` Bludgeoning; Regain `+2` HP
  * `= 2`: `3` Bludgeoning; Regain `+4` HP
  * `≥ 3`: `4` Bludgeoning; Regain `+6` HP
* **Rend (Agi/Str)**:
  * Strike at an adjacent ST with your claws. 
  * Level `4`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `4` Slashing
  * `= 2`: `5` Slashing
  * `≥ 3`: `6` Slashing + `3` Piercing

### Revenant
A greater Undead with a limited capacity for independent thought. It retains much of its skill, even after death. 

* **Power**: Regular, CR: `6`
* **Roles**: Brawler
  * A greater threat than a [Zombie](#zombie), but still one of the more manageable Undead foes. Intended for use in smaller numbers. 
  * Will Attack and defend with its weapon. 
* **Behavior**: 
  * When [bound](#soul-binding-arctough), will only follow its master's commands. Otherwise, wanders aimlessly or stands still, staring into space. But may become hostile if agitated. 
  * May also occur naturally, when the Arcanosphere's winds are agitated near graveyards and fresh battlefields. 
* **Tags**: Undead

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 3     | 3     | 4     | 3     | 3     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 3      | 0      | 30  | 6          | 3D     |                   |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)

**Assets**: Potentially some rusted armor

**Skills**: 
* One weapon Skill of choice, at Level `4`: [Axe](#weapon-axe-strstr), [Long Blade](#weapon-long-blade-agistr), [Polearm](#weapon-polearm-strtough), [Crossbow](#weapon-crossbow-awarawar)

### Spine Thresher
A bone golem with long, rope-y arms made of spinal columns, lined with knife-like bones and tipped with sharp spikes. And they have a tail with a mace-head at the end. 

* **Power**: Regular, CR: `8`
* **Roles**: Artillery
  * A deadly foe that stays out of melee. 
  * Uses Tail Slam to knock nearby enemies back. Otherwise, uses Spinal Whip. 
* **Behavior**: 
  * When [bound](#soul-binding-arctough), will only follow its master's commands. Otherwise, wanders aimlessly or stands still, staring into space. But may become hostile if agitated. 
* **Tags**: Undead, construct

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 6     | 2     | 3     | 4     | 1     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 7      | 4      | 0      | 40  | 4          | 3D     | `6/3/0` Slashing <br> `8/4/0` Piercing <br> `-5` Bludgeoning <br> Poison immune |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)

**Assets**: None

**Skills**: 
* **Spinal Whip (Agi/Str)**:
  * Lash out at a ST with your spinal rope-arms, up to `5` Fields away.
  * Level `4`, AP: `2`, Ob: `Opposed`, Ranged, ST, Innate
  * `≤ 1`: `5` Bludgeoning + `5` Slashing
  * `= 2`: `6` Bludgeoning + `6` Slashing
  * `≥ 3`: `8` Bludgeoning + `8` Slashing
* **Knockback (Agi/Str)**:
  * Lash out at all targets in a `5` Field AoE cone with your spinal rope-arms, knocking opponents away.
  * Level `4`, AP: `2`, Ob: `1`, Ranged, AoE, Innate
  * `≤ 1`: `4` Bludgeoning; Knocked back `2` Field
  * `= 2`: `6` Bludgeoning; Knocked back `3` Fields
  * `≥ 3`: `8` Bludgeoning; Knocked back `4` Fields

### Terrorghast
A huge flesh golem with proportions like a gorilla and a strong carapace of metal, wielding a giant sword. A metal barrel is strapped to its back, and small portholes allow its payload to cast ghostly rays of light. The same light also shines through the cracks in the Terroghast's armor, and through its helmet's visor. 

* **Power**: Elite, CR: `15`
* **Roles**: Disruptor, Shock-Trooper, Tank
  * Tanky and armored, always suffering `-1` Degree of Flanking, this creature has serious staying power. 
  * It is powerful and can force-move foes around with ease. 
  * It has a gimmick in the form of a metal barrel strapped to its back, granting a particular weakness to it. When the barrel is destroyed, the Terrorghast loses much of its power. 
* **Behavior**: 
  * When [bound](#soul-binding-arctough), will only follow its master's commands. Otherwise, wanders aimlessly or stands still, staring into space. But may become hostile if agitated. 
* **Tags**: Undead, construct

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 4     | 3     | 8     | 6     | 2     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 6      | 3      | 60  | 12         | 3D     | `8/4/4` to all <br> Poison immune |

**Traits**:
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)
* [Insurmountable](./strive-core.md#insurmountable--3-points-4-cr)
* [Fast](./strive-core.md#fast--2-points-2-cr)
* **Deadly Power**:
  * A metal barrel containing a highly deadly gas is strapped to the Terrorghast's back. While it has the barrel, it emits a deadly, ghostly miasma, in a `3` AoE radius around. All other creatures caught in the miasma suffer `1D6` Pure Damage every Round. 
  * The barrel has `30` HP and can only be attacked from immediately behind the Terrorghast. If the barrel is destroyed, the Terrorghast powers down, losing the ability to knock enemies around and regains `-1` AP every Round. 

**Assets**: None

**Skills**: 
* **Cleave (Agi/Str)**:
  * Strike at all targets in an AoE cone, up to `4` Squares far, with your sword. 
  * Level `5`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `8` Slashing; Knock-Back `1` Field
  * `= 2`: `10` Slashing; Knock-Back `2` Fields
  * `≥ 3`: `13` Slashing; Knock-Back `3` Fields
* **Thrust (Agi/Awar)**:
  * Thrust your massive sword at a ST, up to `3` Squares far away. 
  * Level `5`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `6` Piercing; Knock-Back `2` Fields
  * `= 2`: `7` Piercing; Knock-Back `4` Fields
  * `≥ 3`: `8` Piercing; Knock-Back `6` Fields

### Zombie
A lesser form of undeath, Zombies are mindless walking corpses in varying stages of decomposition, held together only by magic forces. 

* **Power**: Feeble, CR: `2`
* **Roles**: Tank
  * Zombies aren't dangerous on their own, but en masse, can serve as a mobile meat shield. 
  * Will try to grapple and then Choke a foe. 
  * May also occasionally punch a foe. 
* **Behavior**: 
  * When [bound](#soul-binding-arctough), will only follow its master's commands. Otherwise, wanders aimlessly or stands still, staring into space. But may become hostile if agitated. 
  * May also occur naturally, when the Arcanosphere's winds are agitated near graveyards and fresh battlefields. 
* **Tags**: Undead

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 1     | 1     | 3     | 3     | 1     | 0     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 3      | 2      | 0      | 30  | 6          |        |                   |

**Traits**:
* [Shambler](./strive-core.md#shambler-2-points--2-cr)
* [Sluggish](./strive-core.md#sluggish-4-points--2-cr)
* [Fortified Mind](./strive-core.md#fortified-mind--1-points-1-cr)

**Assets**: None

**Skills**: 
* **Grapple (Str/Str)**: Level `3`
  * Grapple a ST with unyielding grip.
  * Level `3`, AP: `2`, Melee, ST, Innate
* **Choke (Str/Tough)**: 
  * If grappling a ST, choke the life out of them. 
  * Level `3`, AP: `1`, Melee, ST, Innate
  * `≤ 1`: `2` Bludgeoning
  * `= 2`: `3` Bludgeoning
  * `≥ 3`: `4` Bludgeoning

**Legendary Actions**: 

Employ these for *special* Zombies. 

* **Uncanny Dodge**:
  * Up to `3` times per Round, try avoiding an Attack with `3D` and `1` Edge.
* **Trample**:
  * Run up to `6` Fields far, knocking aside all other Characters by `2` Fields, once per Round. 

## Voidlings
When a soul is thrust into the void between realities, it is stretched infinitely thin. Unable to fill the void, it snaps and implodes, bouncing back into reality, but broken. It cannot function as it once did and furthermore, keeps open a tear to the void. It apparates as a monster of swirling shadow, neither quite corporeal, nor fully ethereal. 

Desperate to fill the void within them, they seek out any source of heat and light to try and absorb. The souls of living things are of particular interest, as a Voidling desires to be made whole again. The only way it knows how, is by trying to merge its soul with another. As souls generally occupy a host and will not budge, the host must first be eliminated. As such, Voidlings act with utmost hostility towards living things and will stop at nothing to kill. 

A Voidling does not speak and is neither sapient, nor sentient. It cannot reason and does not negotiate. 

### Void's Breath
This variant of Voidling is vaguely humanoid, its amorphous face stretched out like a beak and its arms ending in spikes of hardened darkness. 

* **Power**: Regular, CR: `8`
* **Roles**: Ambusher, Multiplier
  * A simple, yet tricky foe, which is difficult to harm with mundane means and which will try to spawn more of its own kind, by inflicting Damage to its victims. A challenge for the careless. Employ as a challenge that can increase its own intensity if left alive too long. 
* **Behavior**: 
  * Lurks the darkest shadows it can find, but hops between them frequently to find victims quickly. 
* **Tags**: Voidling

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 4     | 4     | 2     | 2     | 1     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 9      | 3      | 0      | 20  | 4          | 1      | Half (RU) against all except Burning or Electrical <br> `-5` Burning <br> `-5` Electrical. <br> Poison immune |

Traits: 
* **Ethereal Nature**: Its shadowy form isn't quite corporeal and barely suffers physical Damage, but burns well. It is very slowly disintegrating on its own, and unless it finds sustenance, will fade on its own, in a few days. 

**Skills**:
* **Breath Of The Void (Arc/Arc)**:
  * Draw the energy out of a `5` Field AoE cone in front of you. Every living creature also suffers `+1` stack of the **Voidchilled** Condition. Once it reaches `5` stacks on the victim, it resets zo `0` and spawns another Void's Breath. It decreases by `-1` automatically, at the end of the victim's Turn. 
  * Level: `5`, AP: `5`, AoE, Ranged
  * `≤ 1`: `4` Freezing; Foe Tough `≤ 1`: Heal self `+3` HP
  * `= 2`: `6` Freezing; Foe Tough `≤ 3`: Heal self `+3` HP
  * `≥ 3`: `8` Freezing; Foe Tough `≤ 5`: Heal self `+5` HP
* **Cold Spike (Agi/Arc)**:
  * Strike at a ST with a spike of hardened shadow. 
  * Level: `4`, AP: `2`, Ob: `Opposed`, Melee, ST, Innate
  * `≤ 1`: `2` Piercing + `2` Freezing
  * `= 2`: `3` Piercing + `3` Freezing
  * `≥ 3`: `4` Piercing + `4` Freezing
* **Shadow Step (Arc/Arc)**:
  * Disappear into the shadows and re-appear in another shadowy location, up to `20` Fields away. 
  * AP: `1`

### Void's Hunger
This variant of Voidling loosely resembles an eel, with thin arms with which it drags its incorporeal form across the floor. The bloated upper body glows in spots. 

* **Power**: Regular, CR: `10`
* **Roles**: Artillery
  * A dangerous foe that may blast multiple foes with its AoE Damage, but dies easy enough. 
  * Always prefers using Devour Light on light sources, but will also use it if none can be found, as a last-ditch defense. 
  * Will always try to use Light Blast as often as it may. 
* **Behavior**: 
  * Always drawn to light and flame, seeking to devour them. And always migrating towards new light sources, and may disintegrate and fade, if it cannot find any. 
* **Tags**: Voidling

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 4     | 2     | 3     | 1     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 7      | 2      | 0      | 30  | 6          | 1      | Half (RU) against all except Burning or Electrical <br> `-5` Burning <br> `-5` Electrical. <br> Poison immune |

Traits: 
* **Ethereal Nature**: Its shadowy form isn't quite corporeal and barely suffers physical Damage, but burns well. It is very slowly disintegrating on its own, and unless it finds sustenance, will fade on its own, in a few days. 

**Skills**:
* **Devour Light (Arc/Arc)**:
  * Devours all light and flame in a `5` Field AoE cone. 
  * Level: `5`, AP: `3`, Ob: `1`, AoE, Ranged
  * `≤ 1`: `3` Freezing; Heal self `+2` HP, for each light or flame
  * `= 2`: `4` Freezing; Heal self `+3` HP, for each light or flame
  * `≥ 3`: `5` Freezing; Heal self `+4` HP, for each light or flame
* **Light Blast (Agi/Arc)**:
  * Regurgitate devoured light, blasting all in a `5` Field AoE cone. Can only be used if Devour Light was used prior. 
  * Level: `4`, AP: `3`, Ob: `1`, Ranged, AoE, Innate
  * `≤ 1`: `5` Burning
  * `= 2`: `7` Burning
  * `≥ 3`: `9` Burning

### Void's Lament
This variant of Voidling is a floating ball of swirling shadow. Eyes regularly materialize and disintegrate on its body. 

* **Power**: Elite, CR: `12`
* **Roles**: Artillery, Brawler
  * A particularly tricky foe, that floats just out of melee reach, keeping its distance and using a variety of Gazes to deadly effect. 
  * Will use every Gaze it has, one after another, except Lamenting Gaze, which it uses only after all other Gazes. 
  * Lamenting Gaze allows it to heal, increasing its staying power considerably, as it also has significant armor.
* **Behavior**: 
  * Always floats towards minds that it can sense, seeking to oppose them. 
* **Tags**: Voidling

| Agi   | Awar  | Str   | Tough | Wit   | Arc   |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 2     | 4     | 2     | 3     | 1     | 5     |

| BI     | Sprint | Stabil | HP  | Stamina    | Def    | Armor             |
| ------ | ------ | ------ | --- | ---------- | ------ | ----------------- |
| 7      | 2      | 0      | 30  | 6          | 1      | Half (RU) against all except Burning or Electrical <br> `-5` Burning <br> `-5` Electrical. <br> Poison immune |

Traits: [Glider + Floater (`10` Fields above the ground)](./strive-core.md#glider--2-points-2-cr)
* **Ethereal Nature**: Its shadowy form isn't quite corporeal and barely suffers physical Damage, but burns well. It is very slowly disintegrating on its own, and unless it finds sustenance, will fade on its own, in a few days. 

**Skills**:
* **Chilling Gaze (Arc/Arc)**:
  * The Void calls, its gaze is cold and merciless. A ST is chilled to the bone. 
  * Level `5`, AP: `2`, Ob: `Opposed by Toughness`, Ranged, ST, Innate
  * `≤ 1`: `4` Freezing
  * `= 2`: `6` Freezing
  * `≥ 3`: `8` Freezing
* **Doubting Gaze (Arc/Arc)**:
  * Instill doubt into a ST, who begins to question their right to existence. If successful, the target is [Pacified](./strive-core.md#pacified) for `1` Round. 
  * Level: `5`, AP: `2`, Ob: `Opposed by Self-Control`, Ranged, ST, Innate
* **Sickening Gaze (Arc/Arc)**:
  * A victim starts feeling incredibly sick, to the point they must throw up. 
  * Level: `5`, AP: `2`, Ob: `Opposed by Toughness`, Ranged, ST, Innate
  * `≤ 1`: `2` Poison; `+1` Strain
  * `= 2`: `3` Poison; `+1` Strain
  * `≥ 3`: `4` Poison; `+2` Strain
* **Lamenting Gaze (Arc/Arc)**:
  * All targets in a `10` Field AoE cone are stricken with inconsolable emptiness, their soul is briefly drawn from their body, before it snaps back into place. Can only be used after all othr Gazes have been used at least once before. 
  * Level: `5`, AP: `3`, Ob: `1`, Ranged, AoE, Innate
  * `≤ 1`: `4` Psychic; Self `+10` HP
  * `= 2`: `6` Psychic; Self `+15` HP
  * `≥ 3`: `10` Psychic; Self `+20` HP

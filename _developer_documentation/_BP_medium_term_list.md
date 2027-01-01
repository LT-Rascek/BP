#Next non-patch update:
=======================
Note:
[?] - Uncertainty in validity at this time
[version number] - Vanilla version number target

## Codebase
-----------------------

### Activities:
- Rework Dharma `buddhist_retreat_decision` into an activity
- Mass Activity for rites with some sort of liturgical rite [?]
- Ability to host munera (theater particularly) in Roman Ceremonies
	- Option to pay gold or treasury with slightly different rewards
- Cuélebre dragon ritual/celebration for Austres/Cantabrians; possibly a non-hunt hunt?
- Coronation variant for Roman Empires

### Artifacts:
- Remove some artifacts like: Visigothic Votive Crowns
- New Artifacts for adventurer inspirations:
	- A copy of Lucian's "A True Story"
	- A copy of Lucian's "A True Story 2: Truthier and Historical-er"
	- A copy of Lucian's "A True Story 3: Thrice True and Thrice Historical"
	- A copy of the Etruscan Dictionary of Claudius

### Bookmarks:
- Frankish conquest of Trier?
- "Challenge Character" Fix/Replace/Remove
- Copy the portrait modifiers into the DNA settings _and_ tweak the portrait modifiers
- Split bookmarks into "Fall of Empire (476)" and "Afterwards (476-486)"
- Add 479 bookmark
	- Gylericus et al plotting Nepos death in the 479 scenario. Make _actual_ plotter a random character in the court with a hidden grudge to prevent too much player manipulation, with a special plot modifier to put pressure on the player to find out. Make it also a semi-random thing so that they might just be pissing everyone off for no good reason.
	- Nepos has a modifier wherein his tyranny gain is modified and tyranny loss is nerfed to make North Korea mode unappealing maybe even with an effect of imprisoning Glyericus greatly nukes Papal and Empire of the East opinion. Basically, you _can_ block the plot, but you're putting yourself at long-term risk. 
	- Modifier gets removed by imprisoning Glyericus or the plot ending the first time, regardless of outcome.
- New Frankish Bookmark(s):
	- Frankish Steel at least
	- 481 Bookmark as well?

### Buildings:
- Recreate An-Nahrawan from parts of b_an_nahrawan (current Ctesiphon) and b_baquba provinces
- Buildings
	- Implement Sarvestan Palace (or not?)
- Cathedrals:
	- Add necessary cathedrals in history files (Lyon, Jerusalem, &c.)
	- Update the triggers involved for cathedrals
- Temple buildings should be unlocked

### CBs:
- Add in Sub-Roman Transition check for claim wars???
- Odoacer Event War: [?]
	- Augustulus is still landed before "Step 7: Handle the offices if playing with the DLC"
	- This is almost certainly fixable, but requires reworking the entire victory chain

### Council Tasks:
- Judge of the Court needs a second task
- More outcomes for: promulgate_laws

### Cultures
- Name Lists:
	- Rework Armorican namelist. The current Armorican namelist consists entirely of Breton and French names, while the Vasconic one have too many Visigothic names.

### Diarchies:
- Roman Premierships: Diarch Loyalty Overhaul

### Disasters:
- Antioch Earthquake of 526
- Volcanic Winter of 536-540
- Sea influx situation for certain regions (England, Frisia)
	- Nixes development growth, taxation, provides controlled territory advantage

### Dynasty Legacies:
- Add Romanitas legacy

### Decisions:
- Hindu Philosophy should be a decision with options widget instead of event-driven
- Romanization should make the old faith invisible if there's only one, non-existent rite afterwards
- Organized faith variant of Integrate Unreformed Faith
- Review conditions for restoring Rome/Byzantium vis-a-vis region & restored fora [1.21]
- Roman government decision as in adoption of later Admin government in late antique period
- Non-Romans with Roman government get option to transition to vanilla admin instead of adopt Roman government

### Flavorization (20_pam_flavorization.txt):
- Patriarchal Localization needs better restrictions

### Government:
- Feudal Transition Clerical stuff
- Ability for Emperor to intervene directly down the hierarchy [?]
- Aristocratic Khanate form of government to handle stuff like Kidarites, Hepthalites, Kangju, &c.
	- Steppe Overrun flips to feudal, so we need to handle that particular issue
	- Basically, High Tribal for Nomads (Still have obedience, raze holdings, but no domicile and )
	- Nomadic Rulers tradition should unlock tributary war support with nomads
- Special Frankish government for ruling over a bunch of Sub-Romans as a quasi-Tribal (contrast with Gothic or Vandal approach)
	- Reduced influence
	- Increased number of military provinces
	- Marginally faster decay to Feudal Government (it's France, after all)
	- Needs its own government type icon
	- Needs game concept, filter option in localization
- Hunter-Gather government for very low tribals

### Great Projects:
- Projects for Sub-Romans to fight against decay of laws.

### Laws:
- Laws for controlling the baseline power of the Diarchies in Persia/Rome?
- Corruption Laws for Admin Realms
- Currency debasement laws for Admin Realms
- More detail for Roman/Persian taxation

### Mechanics:
- Hegemonies should have an empire-level CB against each other that's terribly devastating (see the Final Roman-Sassanid War or the Gothic War)
   - Should be a great project like the Chinese have
- Frankish inter-confederation wars?
   - If so, unlocks some of the mechanics for Frankish succession.
- Cost to call to war scales with distance?
- Federate Negotiations Interaction?
- Rework Heritage/Language Drift:
   - Mechanic is alright, but needs some polish
   - Intermediate Pillar states?
   - Seems to fire a bit too fast for heritages
   - Tie into migration situation and gate by era?
   - Rework how Romance/Hellenic Culture Traditions et al tie into the drift instead of blanket values
- Consolidate Realms game rule
- Roman Religion vs. Non-Roman Rule
	- Tie Populist Revolt blockers to be instead linked to Non-Roman Law

### Religion Reformation Overhaul
- Unreformed Branching Notes:
	- Set the doctrines to be blocked from being changed for unreformed branch
	- Will have to override `window_faith.gui` button logic
	- Will have to override `window_rite_creation.gui` name block and icon logic
- Unreformed Branching Ancillary Notes:
	- Archeological Complexes should be inheritable so long as the faith has the unreformed parameter
	- Will need to overhaul the doctrine removal in the `religion_on_actions.txt` (file already in game)

### Religion:
- Hepthal Religion:
	- Hepthal religion isn't polyandrous, really
	- Hepthalites should have Male-Only succession?
	- Move Hepthalite religion to be a faith in the steppe religion? Highly Syncretized version perhaps.
- Servant of Assur mechanics
- Revamp marital practices event to be based on `on_county_faith_change` check instead of culture head
- Sanhedrin for Rabbinism?
- Romanization of rite should also add one holy site to the Greco-Roman faith (random eminent, then random other) [?]
	- Also make at least some (namely highly eminent artifacts) applicable as well
- Numerology Special Effect for Children
- Mystery naming hookup for Mystery Religion Tenet
- Review the weights and scales for all virtues and sins set at the religion level
- Nabatean Paganism
- Split Messalianism into Messalianism, Martyrians, and Marcianists
- Split Celtic Paganism into Insular, Continental:
	- Fundamentalism for the Celtiberians as they held out against Romanization
- Finnish Paganism splits into heritage rites
- Custom localizations for himyarite_judaism
- Revamp the following effects that are tied to possibly non-Saints/non-existent-Saints
	- pam_create_saint_fingerbone_relic_effect
	- GetRiteEcumenismFullOrEmpty (New types of ecumenism?)
- Dynamic religious clothes: Decouple clothing triggers from faiths
- Dynamic liturgical language system to replace the various hard-coded systems

### Schemes
- Scheme to study liturgical languages
	- This differs from the current scheme because you can't target anyone for some
- Add scheme for vassals to try and increase aristocratic control laws
	- Might work better as meta-scheme conspiracy talked about in the coop

### Story Cycles:
- Conversion cycle leading up to Inculturated Rite formation
- Roman Reestablishment cycle
	- Based on CK2 Soissons event cycle

### Tenets:
- tenet_fertility_cult, tenet_monothelitism, tenet_unitarianism

### Triggers:
- Overhaul buildings and triggers as they are borked
- BP_title_creation_triggers and every trigger linked within

### General Review:
- "Might want to rework existing religions (Peristani et al) since it's no longer strictly required
   to have everything in it's own file"
- Split Berber Religion from North African as they are really distinct traditions
- Remove the 00_*_Overwrite Religions where applicable and replace with at start doctrine modifications

## Situations
-----------------------
### Christian Situation:
	- Integrate Christian Situation w/o schism or remove wholesale, or create a new one
		- Link in Christian Cycle into BP_roman_decisions.txt events (Inform the Catholic Pope stuff)
	- Figure out how we're going to handle church structure doctrines; in the west it should be tending towards Papal Primacy and Collegiality in the East
	- Antiochene vs. Alexandrian trait and mechanics (Basically like Chariot Teams)
### Chronicle Situation:
	- Add past history to the Chronicle
### Migration Situation:
- Client Kings (Odoacer, Theodoric):
	- Tributary Type tied to Situation
		- Only for Barbarian Polities
			- Only if capital in WRE/ERE, no WRE/ERE/RE holder
	- Prestige Transfer to Roman Emperor, Gains Legitimacy
	- Can be revoked whenever by either for 3 year Truce
- Offer federates during migration wars to end the war and give them a duchy
	- Models how the Vandals/Alans/Suebi were handled during the early Vth century
	- Blocks Migration Wars for a decade or so (if given kingdom)
- Tribal and other buildings get degraded during migration
- Rework heritage/linguistic drift to tie into migration period mechanics
- Migration CB Rework (Part Deuce):
	- Multiple migrators logic:
		- Events to bring vassals into the fight need overhaul
		- Title split when more than one migrating in
	- Better dynamism for names, maybe with some custom localizations?
	- Cut AI prestige price
	- AI migration restrictions (Titles/Prestige Levels)
	- AI more willing to migrate if under a liege of a different heritage or has high authority
### Senate:
	- Senators should be ranked into vir illustris, vir spectabilis, and vir clarissimus, by family renown or other mechanics

## GUI
-----------------------
- Use RICE Nikaya and Pugadalavada icons to build new rite/faith icons
- Add some special type of flag (possibly a straight GUI tenet lookup) to highlight different types of Tenets (Eucharistic, Soteriology, Christology) for easy user identification
- Selection Doctrine Criteria bugs:
	- These relate to the scripted_gui triggers:
		- doctrine_inverted_pluralism_pluralistic_trigger is borked, not showing up for doctrine selection for theism
		- "Overhaul pam_latin_as_liturgical_language_trigger and has_pam_dlc_trigger (and related)
		for localization purposes"

## History
-----------------------
- Large scale fixup of `religion = christian_faith`
- Symmachus latest history changes
- Review all character rites (ugh)
	- convert_christian_chars_to_rites gets replaced
- Archonship of Athens as c_attica holder, modeling the city's semi-free status [1.21]

## Bugs
-----------------------
- The relaunch migration timer stays with the character (maybe an issue?)
- Invalid main rite '%s' for faith '%s'
	- This is related to Nestorianism and Celtic Paganism, but God only knows why this is firing.
- White peace rewards attackers' allies
- Confederate Elective Name borking?

=======================
#MINORITIES:
-----------------------
`#### SEA_MINS` - things for which minorities should get re-integrated
- Link "Find and Adherent" to minority mechanics
- Remove old, outdated localizations
- Minority System Overhaul:
	- Minority decline mechanic
	- Complete code cleanup
	- Bounteous plunder event should have a chance at yielding a minority if the development is high enough

=======================
#NE Asia:
-----------------------
- Readded NE Asia as part of the "Expand the Steppe" Decision

=======================
#Flavor:
-----------------------
This isn't flavorization; this is for things that could use more filling out or are short one-offs
taken from CK2 WtWSMS

Events:
- Stele carving event is based on county culture, not ruler culture; should be ruler instead
	- Needs event injection, but this might need multiple overwrites to achieve
	- Additional logic changes likely

Religion:
- Scythian Religion:
	- Enaree should wear headdresses when in court position
	- Enaree overseeing funerals, needs event injection tweaks
	- Overhaul Enaree Trait Icon with image of Artimpasa
	- Enaree castigating you for your sins events
	- Djiorgwyba/Dzhiorguba festival activity
		- Celebrates Uastyrdzhi, celebrated in November
		- Taken probably from Saint George, so might be created when Christian syncretism is high

# Appendix
==========
## Dynasty Legacies:
----------
Roman Nostalgia: "Rome is the city of echoes, the city of illusions, and the city of yearning."
- Only for:
   - Non-Romans with Sub-Roman government
   - Mutually exclusive with Despoliation
Level 1: 'Hope for Rome'
   - Reduces frequency of Sub-Roman degradation events
Level 2: 'Protection of Rome'
   - Get a 10-year dynasty modifier blocking most CBs from Roman Empires
   - Unable to promote culture or convert Roman provinces for 30 years if not Roman (dynasty modifier)
   - Your non-Roman vassals may shift towards feuding
Level 3: 'Respect for Rome'
   - Get a 10-year dynasty modifier blocking most CBs from Roman Empires
   - Immediately maximizes non-Roman law in favor of Romans and blocks shifting downwards when your dynasty rules
   - All Roman houses in your polity immediately shift to Faithful level of relations
   - Your non-Roman vassals may shift towards feuding depending on relations (Despoliation always does)
Level 4: 'Faith in Rome'
   - Get a 10-year dynasty modifier blocking most CBs from Roman Empires
   - You adopt the nearest Roman state faith if available, otherwise the closest Emperor's faith, else the majority faith of Romans in your realm
   - Your polity adopts the nearest Roman state faith if available, otherwise the closest Emperor's faith, else the majority faith of Romans in your realm
   - Your non-Roman vassals may shift towards feuding (zealous house heads not of a Righteous Roman faith always do)
Level 5: 'Emulation of Rome'
   - Cost to hybridize & acceptance to hybridize with Roman culture sharply reduced if a culture in your realm still has "Romance/Hellenic Culture" (only applies once)
   - Unlocks "Romanitas" Dynastic Legacy
   - Your non-Roman vassals may shift towards feuding
   - Change COA frame to match Roman culture of your realm [IS THIS ACTUALLY POSSIBLE?]
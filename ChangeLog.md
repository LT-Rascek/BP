#2026-MM-DD v0.4.0
==================

## Mechanics
------------

### Rite Cultures:
Culture and Religion no longer are fully disjoint, something that long felt off in the mod.
Instead, we've attached a notion called "Rite Cultures" to every rite. This, in particular,
interacts with conversion of counties and characters, as well as with the "Ethnic Religion" and
the "Communal Identity" Tenets. As a rule all rite cultures of a given rite are considered the
same for various parameters, such as "Communal Identity's" "Promote Culture Speed if same
Rite" parameter. This allows for certain rites to have large umbrella rites, such as Gothic
Christianity (or "Ulfilanism" in the mod), to have a broad notion of identity.

New rites always have their creator's culture when created, and there exists a decision to bind
a culture to a rite, if you are the Culture Head, no rite in your faith has your culture as a
Rite Culture, and your culture is of the same Heritage Group as another Rite Culture. In mod
terms, this decision was taken by the Skirians, Burgundians, and Vandals, leading them to be
associated with Gothic Christianity despite not being Goths themselves.

Additionally, when cultures diverge or hybrids are created, the culture is automatically bound
to the rite of its parent with whom it shares a heritage. This allows Ethnic Religions like
Bathouism and Rabbinism to continue to share the same faith and sense of "sameness" as their
cultures evolve, and removes the old, clunky "Faith Culture"/"Child Faith Culture" mechanics in
v0.3.1.

### Complete Religion/Faith/Rite Overhaul
Religion has been completely overhauled in v0.4.0, in line with Vanilla 1.21.\*. Many
individual pagan faiths became rites under a singular faith, such as Irimonic Paganism, Visclan
Paganism, &c. being rites under the Germanic Paganism Faith. Likewise, the Miaphysite and
Chalcedonian faiths combine their respective rites into a singular umbrella. Additional rites
have been added where appropriate; for example, the Goths, Vandals, Visigoths, Skirians all use
the "Ulfilanism" Rite of Arianism.

Considering each religion in v0.3.1 as a separate rite, as of v0.4.0, WtWSMS adds 109 rites, of
which 37 are new to v0.4.0, providing a high-degree of granularity and precision to Religious
expression.

Historical-only faiths have also been added in the form of Second Temple Judaism, Apostolic
Christianity, and Ante-Nicene Christianity, avoid polemical and over theological
interpretations of historical character's religious affiliations.

### Complete Doctrine Overhaul
All doctrines in the game have been overhauled, many quite extensively. The Preservation
Doctrines are all exposed and have _additional_ gameplay effects, and the Theism Doctrines have
been further extended and modified to provide additional granularity and gameplay interactions.

In particular, the "Polytheism" Doctrine now unlocks the "Determine Personal Deity" Decision,
which is available in generic form for all Polytheists and has unique forms for several
religions, such as Bon.

### Complete Tenet Overhaul
All Tenets have been reviewed, and numerous new Tenets added, especially covering Christian
Christological, Pneumetological, and Soteriological beliefs. 21 new Tenets have been added, and
those kept from v0.3.1 have undergone significant overhaul, as have several Vanilal Tenets. As
WtWSMS is a Late Antiquity Mod, we have our own versions of the Miaphysitism and Monophysitism
Tenets, completely separate from Vanilla's and do not require any DLC to use!

### Complete Holy Site Overhaul
The Holy Sites per Faith have been reviewed and down-selected; while some, like
Chalcedonianism have 9, other have as few as 4 for very small faiths, and many have had
large-scale changes to what Holy Sites the faiths have. Many Holy Sites have unique effects,
like Olympia (for example, provides Hastiluder Foot and Horse Experience gain if made into an
Eminent Site), while all have been examined to improve effects. For example, Jerusalem's +20%
conversion bonus now only applies between faiths that _actually_ view Jerusalem as a holy site.

No longer will the Druids at Stonehenge by swayed by the fact that your faith controls some
city they've never heard of!

### Other Major Changes
- Inculturation Tenet: This Tenet models the tendency towards inculturation seen by Christian,
Jewish, and Buddhist faiths during the period. Unlike Syncretism, Inculturation aims to convert
the unreformed faith, and has an implicit conversion malus, prevents creation and modification 
of clerical, and reduces the risk of populist revolts in Rite Culture counties. When chosen as
a Personal Tenet by a ruler or their realm priest, the Tenet increases the conversion speed in
Rite Culture counties significantly, further reduces the risk of populist revolts in unreformed
Rite Culture counties, and enables rulers to ask neighboring tribal rulers with unreformed rite
of a related culture.

However, there is a chance that counties of the rite will revert back to their unreformed faith
if the fervor drops too low, and choosing Inculturation as a Personal Tenet reduces those odds.

- Greco-Roman Doctrine: The Greco-Romanist Faith, the umbrella holding Roman Paganism, Gallic
Paganism, Hellenic Paganism, &c. have a unique doctrine, "Interpretatio Romana"/
"Ellinikí Ermineía", which models the general tendency of Hellenists to view other pagan's
deities as expressions of their own and incorporate those deities into the Hellenic Pantheon.
The doctrine gives a +1 Bonus Heresy Protection, +1 Divergence Protection, Raises the Heresy
Threshold by 20, and views other Pagan faiths as Astray instead of Hostile (and is in turn
viewed as Astray instead of Hostile by them). Additionally, this doctrine enables unreformed
polytheistic faiths to be incorporated into the Greco-Roman faith under certain conditions,
which (in gameplay terms) was how Gallic Paganism was folded into the Roman religious milieu.
It requires controlling a majority of the unreformed rite in question, and either being the
head of rite or controlling the head of rite as a puppet, and is available once every 50 years,
globally.

- The Enaree interactions in CK2-WtWSMS have returned. The "Scythian Traditions" Doctrine 
unlocks the Court Enaree Court Position and two Decisions. The Court Enaree is a courtier who
is paid in Gold and Piety and at a baseline, provides Mystic Lifestyle Experience Gain and a
Monthly Piety Gain Multiplier, while he has a Monthly Piety Gain Multiplier, Spiritual
Fulfillment Gain Bonus and Spiritual Fulfillment Loss Bonus. The first decision is to summon an
Enaree if the Enaree Court Position is empty or the Court Enaree has a Terrible Aptitude, and
the second allows a ruler to consult his Court Enaree on some matter, potentially granting a
temporary (or even permanent attribute) boon or nerf, with the odds of more extreme results
occurring as the Enaree's aptitude increases, as the Enaree's view of the future becomes more
certain.

- All Polytheists have access to the "Determine Personal Deity" decision, with the "Patron
Gods" tenet being overhauled (and allows for Non-Montheist, Non-Agnostic characters to use the
decision as well). There is a set of generic modifiers for faiths, with some religions such as
Hellenism, Zoroastrianism, Bon, Theravada, and others having unique deities.

### Important Minor Changes
- Certain Tenet selections, both as Personal and Core Tenets, depend on the "Writing"
Innovation to be able to be chosen (e.g., Scholasticism)
- Certain Tenets are mutually exclusive at the Personal and Rite level, particularly those
concerning Exegesis and Soteriology, or between Communal Identity and Ethnic Religion
- Removed Minorities in preparation for Vanilla 1.21.\* Changes (Silk & Silver)

## Doctrine Changes
-------------------

### General Changes:
- Added a large number of saints for various Abrahamic faiths, as appropriate
- Marcionism split into three rites in line with WtWSMS-CK2's Branch system, with Potitianism
being the main rite of the Marcionist faith. Marcionists also have a faith doctrine leading to
viewing Judaism and Jewish Syncretism as Evil.
- Several Eastern Christian Liturgical Rite doctrines, such as Alexandrian, Byzantine, and
Antiochene, unlock the "Commission Icon" decision.

### Theism Doctrines
- "Monotheist" Doctrine: Views all unrelated rites as Evil.
- "Henotheist" Doctrine: Views all unrelated rites as Evil, unlocks more Tenets than
"Monotheist"
- "Polytheist" Doctrine: View all unrelated rites as Hostile, unlocks the "Determine Personal
Deity" Decision.
- "Monist" Doctrine: Views all faiths as Astray.
- "Agnostic" Doctrine: Views all faiths as Astray, as well as the "Philosophical Movement"
Tenet, Blocks Holy Wars, and makes it so that both the "Cynical" and "Zealous" Traits do not
effect the number of Personal Tenets one may have. There is an additional +10% Monthly Prestige
and -10% Monthly Piety for all characters of that faith.

### Preservation Doctrines
- "Canonical" Doctrine: unlocks "Monasticism Encouraged" and "Monasticism Accepted" 
Doctrines, "Central Sacraments", "Fundamentalist" Doctrine, both Spiritual and Temporal
"Head of Faith" Doctrines, as well as many tenets. It also reduces the Heresy Threshold by
5.
- "Scriptural" Doctrine: unlocks "Monasticism Encouraged" and "Monasticism Accepted"
Doctrines, "Fundamentalist" Doctrine, both Spiritual and Temporal "Head of Faith"
Doctrines, as well as some Tenets. It also provides +1 divergence protection.
- "Mythic-Literary" Doctrine: unlocks "Monasticism Accepted", "Fundamentalist" Doctrine,
and both Spiritual and Temporal "Head of Faith" doctrines. It raises the Heresy Threshold
by 5 and provides +2 divergence protection.
- "Oral Storytelling" Doctrine: It raises the Heresy Threshold by 10 and provides +3
divergence protection, and is only valid to be selected if the faith already has the "Oral
Storytelling" Doctrine.

### Other Doctrines:
- Scythian Faith Doctrine makes Hashishiyah a virtue
- Sacraments doctrines now trigger +100 divergence to change
- Dorsutdin no longer converts a county to the head of faith's culture
- "Monasticism Encouraged" requires clergy to be monastics
- The implicit Monasticism of Buddhist, Jain, and Nastika faiths has been removed, instead
using "Monasticism Encouraged" doctrine
- Hinduism uses "Monasticism Accepted" instead of "Monasticism Encouraged"
- Added "Greco-Roman Polytheism" doctrine
	- Provides greater divergence Tolerance
	- Treats, and is treated by, other pagans as astray
	- Raises Heresy Threshold significantly and reduces rite divergence fervor impact

## Tenet Changes
-------------------

### New Tenets
- 8 Christological Tenets added, including Arianism, Anomoeanism, Apollinarism,
Dyophysitism, Eutychianism, Miaphysitism, Modalism, Monophysitism, and Nestorianism, each with
different gameplay effects as well as being mutually exclusive, either as a Core or Personal
Tenet.
- 3 Soteriological Tenets added, including Antinomianism, Pelagianism, and Total
Depravity, all are mutually exclusive as either Core or Personal Tenets.
- A Tenet for the Pneumatomachians, Pneumareneomaism, was added
- Added 9 new Tenets, including "Alexandrian School", "Antiochene School", "Animal Sacrifice",
"Eunuch Priesthood", "Hero Cults", "Inculturation", "Mystery Religion", "Numerology", and
"Philosophical Movement"
- Added Egyptian and Zoroastrian Syncretism Tenets, in line with how Vanilla Syncretic Tenets
function

### Tenet Changes
- Overhauled all WtWSMS Tenets in v0.3.1, including "The Bridal Chamber", "Complex Exegesis",
"Ecstatic Prophecy", "Ethnic Religion", "Redeeming Struggle", "Rigorism", and
"Unrelenting Warfare"
- "Communal Identity" Tenet completely overhauled, with its parameters reflecting the Rite
Culture mechanic instead of the Liege's Culture. Selecting as a Personal Tenet increases same
faith Taxes and Levy Reinforcement Rate.
- "Pursuit of Power" has been overhauled and now provides +25% Influence Level Impact, Enemy
Hostile scheme and Political Scheme success chances. If a Personal Tenet, it reduces Tyranny
gain, direct vassal opinion, title creation cost by 50%, +10% success chance to owned hostile
schemes, unlocks the "Assume the Conqueror's Mantle" Decision, and provides +5 Spiritual
fulfillment from winning wars against rulers.
- "Christian Syncretism" is unavailable to Jewish Rites, as they use the "Messianic" doctrine
instead of the tenet.
- "Sun Worship" is now available if the rite is unreformed or the main rite has the tenet.
- "Gnosticism" can learn _some_ of the new Tenets in WtWSMS when taken as a Personal Tenet.
- "Patron Gods" is available as a Core Tenet if the rite has neither the "Agnostic" nor
"Monotheist" Doctrines

## Other Changes
----------------

### Tweaks
- The Pet Cat story cycle has additional benefits for Egyptian and Egyptian-Syncretic faiths
- No faith or rite starts with "Anointment Required"; those that would in Vanilla instead use
"Anointment Permitted"
- Made Zabadonay (Province 5925) Desert Mountain instead of Drylands, lining up with the height
 map
- Removed WtWSMS "Erudite" trait as Vanilla has overtaken it.

### AI Behavior Changes
- AI will not convert same faith counties unless the county culture is not a rite culture
- If an AI is of the faith of a state rite and the state rite does not have the AI's culture
as a rite culture, it will not use the "Adopt State Rite" decision

### Council Tasks
- Reduced malus from trying to Promote Culture in counties not adjacent to another of the
culture
- Added non-adjacent maluses for converting counties. If not adjacent to the same faith,
conversion speed is reduced by 67%. Otherwise, if not adjacent to the same rite, conversion
speed is reduced by 33%. This never applies to the character's capital county.
- Trying to convert counties away from the faith of a state rite reduces conversion speed by
33%.
- Promote Culture and Convert County tasks now take at most 25 years to complete, regardless of
circumstances

### Cultures
- Irish culture no longer has the "Polygamous" Tradition
- Bavlim culture use MENA clothing instead of Byzantine clothing
- Sardinian uses "Ancient Miners" instead of "Stalwart Defenders"
- "Hirds" Tradition is more readily available
- "Formalized Rituals" Tribal Innovation or a reformed faith unlocks the"Demand Conversion"
interaction with unreformed landed vassals
- "Formalized Priesthood" Classical Antiquity Innovation unlocks the "Demand Conversion"
interaction with landed vassals in general

### Decisions
- "Pass Cultural Law" Decision will not refund 500 prestige now
- "Automutilation" Decision revised; it has increased odds of wounding, and will now give a
random amount of stress, but more likely to be a small amount if Zealous
- "Consecrate Bloodline" Decision not available to Jews, as "House of David" Trait replaces it
for Judaism
- "Create a Head of Faith" decision overhauled. It now required the "Formalized Priesthood"
Innovation, requires your rite to have some form of Head of Faith, requires controlling at
least 67% of your faith's counties, if you are not an independent ruler, you must be of your
top liege's religion, and is blocked by activities and physical limitations (like incapable).
- Removed the following decisions as overcome by mechanics:
	- "Establish an Autocephalous Church"
	- "Adopt the Blot"
	- "Adopt Human Sacrifice as a Tenet of..."
	- "Adopt Warmongering as a Tenet of..."
- Revised the following decisions in light of new mechanics:
	- "Automutilation"
	- "Raise Agonisitci"
	- "Select Hindu Philosophy"
	- "Commission Icon"
- Added decision to enable characters to abandon federates when the holder and title heir are
either Roman or the top liege's culture.

### Governments:
- Overhauled Federates: Federates are no longer automatically generated, but instead only come
from the federate negotiation or direct player grant; this should make Federate government
status more consistent and stable.
- The cost to use federate troops is variable. Being allied, regardless of other relations,
reduces title troop borrowing costs. Being friends (of any type) or lovers (if not having
negative relations) reduces costs. Being rivals, nemeses, or the federate having a grudge (if
not lovers), increases costs notably. Regardless, Federate troops are not more expensive to use
than standard administrative soldiers, and often cheaper.
- Tweaked the recruitment and maintenance costs of Federate troops, allowing for larger armies,
as landed Federates were capable of mustering large portions of their societies.

### Interactions
- Added "Ask for Conversion" interaction. Similar to the "Demand Conversion" interactions, this
is available with the "Inculturation" Personal Tenet. It applies to neighboring rulers whose
cultures are related to Rite Cultures and have an Unreformed Faith. This interaction models the
spread of Gothic Christianity among the Germans, such as Flaccitheus of the Rygir embracing
Gothic Christianity.

### Laws
- "Non-Roman Minority Rule" Laws: Being a non-Roman Ruler of a Sub-Roman realm has an implicit
25% reduction in conversion speed, and if the county faith is the same faith as a state rite of
any Roman Empire, an additional speed reduction is applied. The speed reduction varies,
depending on how accommodating the ruler is to the Romans.
- Removed Kurutlai Elective Succession, as it is overtaken by "Khans of the Steppe"

### Rules
- Added "Patristic World" as a game rule, wherein the tenets and doctrines of heresies and
pagan faiths are taken from Patristic sources without nuance.
- Removed WtWSMS custom default conversion and culture promotion rates, as new game mechanics
have superseded them
- Removed WtWSMS tweaks to Strong Believers tenet conversion nerf, as other mechanics now
supersede it
- Added game rule to disable the Migration Situation splash event at game start

### Traits
- "Enaree" Trait: No longer grants stewardship or learning bonuses, Mendicant Mystic characters
will spawn with the "Enaree" trait for Scythian faith characters, the fertility nerf changed to
-90%, in line with CK2-WtWSMS.
- "House of David" Trait: Has opinion modifiers attached, especially with Marcionists

## History
----------
- Ajax, Saint Patrick, and Severinus of Noricum have the "Herald" trat at start
- Added some Arian saints including Ulfilas
- Added many saints and venerated ancestors for Christian and Dualist Faiths

## Interface Changes
--------------------

### GFX
- Added some Men-At-Arms graphics
- Added religion-specific illustrations for the "Raise Runestone" decisions
- Added triggered icons for certain faiths in certain circumstances
- Updated many icons related to religions

### GUI
- Changed map font to use the CK2 Map Font
- "Revoke Federate" interaction moved to Vassal Category

### Localization
- The Church of the East is now labeled "Trenkyanism" Faith, combining the Aramaic term for two
natures (Trēn Kyānē), in line with how the Oriental Orthodox Churches fall under the umbrella
of Miaphysitism.
- Renamed Religious Innovations:
	- "State Religion" is now "Formal Priesthood"
	- "Doctrine and Dogma" is now "Orthopraxis and Orthodoxy"
	- "Scriptural Canon" is now "Theology"
- Added more culture-related localizations for cultural innovations
- Renamed "Greco-Roman Social Tradition[s]" to "Greco-Roman Social Mores[s]"
- Renamed "State Religion" innovation to "Organized Religion"
- Fixed the Celtic Church using anachronistic names for it's saints

## Bug Fixes and Localization
------------------------------
- 2000th Anniversary of the Gothic Kingdom decision now requires one to be an independent,
  landed ruler
- Automutilation decision properly applies risk of wounding
- Now that migration wars include some Men-At-Arms, the Migratory armies use supply
- Fixed lack of interaction between the Messianic and other Halakha doctrines
- Single county grants where the only holding is tribal will be tribal now for Roman
  governments
- Fixed bug with "Revoke Federate" interaction
- Fixed up some inaccurate law applications during successful revolts
- Fixed bug where High Tribal Organization would temporarily decline as a result of Civil Wars
- Fixed up Temple Building related construction bugs

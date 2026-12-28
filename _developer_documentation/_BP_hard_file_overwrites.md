# Files that MUST replace Vanilla files (and why):
=================================================================
common/achievements/fp1_achievements.txt : Removing achievement references
common/achievements/standard_achievements.txt : Removing achievement references
common/bookmarks/bookmarks/00_bookmarks.txt : Overwriting Vanilla Bookmarks
common/bookmarks/groups/00_bookmark_groups.txt : Overwriting Vanilla Groups
common/casus_belli_types/10_tgp_japan_wars.txt : Remove headache-inducing wars
common/culture/eras/00_culture_eras.txt : Extensive rewriting
common/cultures/innovations/00_<era>_innovations.txt : We changed some fundamental innovations here
common/cultures/pillars/00_heritage.txt : We made some fundamental changes here
common/cultures/pillars/00_language.txt : We made some fundamental changes here
common/customizable_localization/00_divinity_custom_loc.txt : A hard overwrite required
common/decisions/tutorial_decisions.txt : Removed tutorial decisions
common/dynasties/01_vanity_dynasties.txt : Some removals required
common/dynasties/05_tgp_dynasties.txt
common/dynasty_houses/00_dynasty_houses.txt : Had to do a hard overwrite (removal)
common/event_backgrounds/01_event_backgrounds.txt : Had to do a hard overwrite [Vanilla 1.16]
common/flavorization/00_title_holders.txt : Had to do a hard overwrite (removal), updated titles for new governments
common/great_projects/types/00_great_project_types.txt : removing Chinese Great Projects
common/landed_titles/*.txt : Had to do some hard file overwrites
common/on_action/fp2_on_actions.txt : Remove on-actions relating to lyonese monk
common/on_action/game_start.txt : Hard event overwrites
common/on_action/prison_on_actions.txt : Hard event overwrite
common/on_action/religion_on_actions.txt : Hard on-action overwrite
common/on_action/title_on_action.txt : Hard on-action overwrite because PDX presumes the existence of a dynastic cycle
common/on_action/war_on_actions.txt : Hard on-action overwrite because there's a "no CB" error when using various dispatches
common/on_action/yearly_on_actions.txt : Hard on-action overwrite; removed achievement flags causing issues
common/on_action/yearly_groups_on_actions.txt : Removed deleted event references
common/province_terrain/00_province_terrain.txt : Hard overwrites
common/religion/doctrines/01_doctrines_religions.txt : Added new religion families
common/religion/holy_sites/00_holy_sites.txt : No b_vaticano, c_pest, c_esztergom anymore
common/religion/religions/00_*.txt : We overwrite a number of default faiths
common/scripted_character_templates/00_pool_repopulation_character_templates.txt (1 error remains if we don't)
common/scripted_character_templates/03_fp2_character_templates.txt : Removed conversos references
common/story_cycles/story_cycle_lyonese_monk.txt : Removed lyonese monk related stuff
common/tax_slots/obligations/00_clan_tax_collector.txt : Seems to be required (1.13.0)
common/tutorials/* : Removed
common/tutorial_lesson_chains/* : Removed

# Events:
events/historical_artifacts_events.txt : easier to directly override
events/dlc/fp1/fp1_scandinavian_adventurer_events.txt : Just faster to update the whole thing (trigger change)
events/dlc/tgp/tgp_silk_road_events.txt : Just faster to update the whole thing (trigger change)
events/test_debug/debug.txt : Just faster to overwrite the whole thing
events/global_culture_events.txt : Remove all these events as we'll use different mechanics
events/mpo_misc.txt : Prevent sudden cropping up of ahistoricla cultures
events/tutorial_events.txt : Removed tutorial events

# GFX
gfx/portraits/portraits_modifiers/01_beards.txt : Removed references to removed Vanilla faiths
gfx/portraits/portraits_modifiers/01_clothes.txt : Removed references to removed Vanilla faiths
gfx/portraits/portraits_modifiers/01_headgear.txt : Removed references to removed Vanilla faiths
gfx/portraits/portraits_modifiers/50_beards_scripted_characters.txt : Removed references to Vanilla scripted chars
gfx/portraits/portraits_modifiers/50_hairstyles_scripted_characters.txt : Removed references to Vanilla scripted chars
gfx/portraits/portraits_modifiers/50_headgear_scripted_characters.txt : Removed references to Vanilla scripted chars

# History
history/characters/* : Obvious reason
history/titles/* : Obvious reason
history/provinces/* : Obvious reason
history/struggles/tgp_dynastic_cycle_history.txt : Suppressing the whole Chinese mechanic

# Files that replace Vanilla files but probably/possibly shouldn't:
=================================================================
common/buildings/00_common_buildings.txt : Soft overwrite of common buildings not working (circa 1.5)
common/decisions/80_major_decisions_middle_europe.txt : Throws errors if not (circa 1.6.1.2)
common/religion/doctrines/00_core_tenets.txt : All tenets must be in the same file (circa 1.4.4)
common/script_values/02_religion_values.txt : Needs a hard overwrite for some reason (circa 1.6.1.2)

# Files that still use 'change_government' instead of BP gov conversion effects:
==============================================================================
events/activities/hold_court_activity/hold_court_events_general.txt: Only has theocracy change gov't, so **should** be fine
events/decisions_events/major_decisions_events.txt: major_decisions.0002 is orphaned now, so it shouldn't matter

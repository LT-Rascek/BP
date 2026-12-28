# Tech Debt Tracking

## Summary
This file is to track various forms of tech debt that should be resolved eventually.
Because that is mostly being kept in people's heads, but there's evidence of better ways.
Tech debt should primarily be resolved during lulls between DLC updates.

# Tech Debt List

1. 07_dlc_ep3_scripted_effects_BP_overwrite.txt: admin_change_government_effect
- This is probably where all the _admin_ special title hooks should go. This would make us much
more Vanilla-compliant, and the original code was generated long before admin. We should further
emulate `title_on_actions.txt` to handle the dynastic Roman governments.

2. Update `*.info` files to `*.md`

3. Validator Fixups
- Check gfx folder \*.txt files; doesn't seem to do that
- Localization: check that "#...#!" properly ends
- Localization: check that quotes open and end on lines
- Write localization checking code to double check everything being localized (non-trivial)

3. Mechanic Tech Debt
- See about tax slot fixes
- Clarify government_is_centralized flag
- Tweak dynastic aristocratic control laws to push more towards decline in some manner
- Cleanup character history files to be more organized again (i.e., breakup all the extra new character files into existing ones and resort files)
- Use new dynasty name code list to remove all the fictional tribal names
- Update pool_repopulation_character_templates for new cultures in game

4. Game Concepts Tech Debt
- General Game Concept Cleanup and consolidation

5. Flavorization Tech Debt
- Resort Name list Files
- Start the cleanup and standardization of the title/rank flavorization.
   - Priorities are all over the place
   - Sync more with CK2 lists where possible
   - Use Yabghu et al for various Iranic Huns and such

6. Map Tech Debt

Map:
Some of the Duchy capitals don't have a Duchy Building Slot.
Because in their landed title file, they are not the first county listed after the duchy as
stated in https://ck3.paradoxwikis.com/Map_modding. As a side effect, there's a non-duchy titles
that do have that slot. Affected county title IDs that I could find in no particular order;
- Duchy Issues:
   - c_beja
   - c_sevilla
   - c_mora
   - c_tarragona
   - c_calatayud
   - c_santiago
   - c_zaragoza
   - c_reggio_calabria
   - c_napoli
   - c_fermo
   - c_aquileia
   - c_embrun
   - c_viennois
   - c_toulouse
   - c_poitiers
   - c_orleans
   - c_sens
   - c_ile_de_france
   - c_guines
   - c_cologne
   - c_strassburg
   - c_ulm
   - c_augsburg
   - c_karnten
   - c_bamberg
   - c_bergh
   - c_groningen
   - c_hamburg
   - c_branicevo
   - c_cetina
   - c_branicevo
   - c_rhodos
   - c_pacatiana
   - c_nikaea
   - c_melitene
   - c_jaffa
   - c_negev
   - c_labda
   - c_ghadames
   - c_satif
   - c_faras
   - c_dhofar
   - c_muscat
   - c_nasibin
   - c_kirkuk
   - c_maragha
   - c_farah

- Symmachus Branch Stuff for cultural title names
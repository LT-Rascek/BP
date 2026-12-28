# Tech Debt Tracking

## Summary
This file is to track various forms of tech debt that should be resolved eventually.
Because that is mostly being kept in people's heads, but there's evidence of better ways.
Tech debt should primarily be resolved during lulls between DLC updates.

# Known Tech Debt

1). 07_dlc_ep3_scripted_effects_BP_overwrite.txt: admin_change_government_effect
- This is probably where all the _admin_ special title hooks should go. This would make us much
more Vanilla-compliant, and the original code was generated long before admin. We should further
emulate `title_on_actions.txt` to handle the dynastic Roman governments.

2). Update `*.info` files to `*.md`
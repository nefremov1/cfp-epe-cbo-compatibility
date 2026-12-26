CFP + EPE + CBO Compatibility — 0.6.0 (global shoulder and upper-body muscle visual adjustments)
CK3 1.21.x; user's 2026-12-26 snapshot.

Extract folder and .mod directly into the CK3 mod directory, overwriting this
patch's prior files. Keep CFP CBO Patch 2.10 and EPE CBO Patch 4.7 enabled.
Keep this mod LAST in the actual enabled_mods array. Start a NEW game.
No changes to original mods. Rollback: disable this patch.

0.1.0 and 0.2.0: 13 previous override files preserved byte-for-byte.
0.3.0: replace 178 obsolete DNA accessory references with exact current
author values for the same character; remove one outdated manual clothing
override that current EPE no longer specifies.
Restore 156 missing gene entries for 12 EPE character records, using the
deterministic weighted median of the CBO/EPE author's generalized ethnicity
distribution (these specific character values were not defined by the author).
Restore 10 missing DNA identifiers from current EPE; CBO-specific DNA values
from the original CBO record for the same character where present, otherwise
use the same deterministic author distribution median. Existing DNA is retained.
Remove four obsolete duplicate entities from the old EPE CBO asset; keep the
four current EPE variants with their updated model and texture paths.

0.3.0 runtime verified: all 349 targeted records disappeared, no new records.
0.4.0 removes only the five conflicting EPE English localization keys, retaining
Congenital Beauty 4.1's intentional definitions and every other EPE key.
All prior override files are byte-identical. Requires Congenital Beauty 4.1.
0.4.0 runtime verified: error(10).log matches the reference error(6).log after timestamp normalization. Visual testing is ongoing.
Physical model/texture/animation files not included in the source snapshot.

0.5.0: at user request, all three gene_bs_shoulders curves in the CBO Animation
hips gene file are fixed to their original value at input 0.0. Other hip
and shoulder settings and age presets remain unchanged; the DNA itself is
not edited. This applies globally, including characters without clothing.
Validate appearance/clipping and error log in game. To reverse only this
change, restore v0.4.0 AND remove common/genes/hips gene.txt from this patch.

0.6.0: at user request, fix the gene_bs_upper_body_muscle visual response
to its original value at input 0.25 (25%) globally. Three linear value ranges
and eight response curves are fixed at the interpolated original output;
all age filters, clothed-shoulder tags and other muscle genes remain intact.
The 0.5.0 shoulder adjustment is preserved. DNA is not edited.
Validate in game; this affects all characters, including without clothing.
To undo only this change, restore v0.5.0 AND remove this patch's
common/genes/muscles gene.txt.
